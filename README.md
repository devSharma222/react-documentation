# Production-Ready Products Page with Filters

A comprehensive guide for building a scalable, performant, and maintainable filtered products listing page in React + TypeScript.

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Project Structure](#project-structure)
3. [Core Patterns & Best Practices](#core-patterns--best-practices)
4. [Complete Implementation](#complete-implementation)
5. [Performance Optimization](#performance-optimization)
6. [Testing Strategy](#testing-strategy)
7. [Common Pitfalls](#common-pitfalls)
8. [Advanced Patterns](#advanced-patterns)

---

## Architecture Overview

### Key Design Decisions

```
┌─────────────────────────────────────────────────────────────┐
│                         ProductPage                          │
│  ┌────────────────┐                  ┌──────────────────┐   │
│  │  Filter Panel  │                  │  Product Grid    │   │
│  │  - Search      │                  │  - Product Cards │   │
│  │  - Category    │  ──────────────▶ │  - Pagination    │   │
│  │  - Price Range │   Filtered Data  │  - Sort Controls │   │
│  │  - Sort        │                  │                  │   │
│  └────────────────┘                  └──────────────────┘   │
│         │                                      │              │
│         │                                      │              │
│         ▼                                      ▼              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           URL Search Params (Single Source of Truth) │   │
│  │   /products?category=electronics&priceMin=100&page=2 │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│                          ▼                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Custom Hook: useProductFilters          │   │
│  │   - Parse URL params                                 │   │
│  │   - Provide updateFilters()                          │   │
│  │   - Validate inputs                                  │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                    │
│                          ▼                                    │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              Custom Hook: useProducts                │   │
│  │   - Fetch from API with filters                      │   │
│  │   - Handle loading/error states                      │   │
│  │   - Debounce search queries                          │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### Why This Architecture?

1. **URL as Single Source of Truth**
   - Shareable links (users can copy/paste URLs)
   - Browser back/forward navigation works
   - Bookmarkable searches
   - SEO-friendly (search engines can index filtered pages)
   - No hydration issues in SSR

2. **Custom Hooks for Separation of Concerns**
   - `useProductFilters` - URL state management
   - `useProducts` - Data fetching logic
   - Components stay presentational and testable

3. **Server-Side Filtering**
   - Cannot load millions of products client-side
   - Reduces bandwidth and memory usage
   - Enables efficient pagination
   - Database does the heavy lifting

---

## Project Structure

```
src/
├── features/
│   └── products/
│       ├── components/
│       │   ├── ProductPage.tsx           # Main container
│       │   ├── ProductList.tsx           # Product grid/list
│       │   ├── ProductCard.tsx           # Individual product
│       │   ├── filters/
│       │   │   ├── FilterPanel.tsx       # Filter sidebar container
│       │   │   ├── SearchBar.tsx         # Search input
│       │   │   ├── CategoryFilter.tsx    # Category selector
│       │   │   ├── PriceRangeFilter.tsx  # Price min/max
│       │   │   └── SortDropdown.tsx      # Sort options
│       │   ├── Pagination.tsx            # Page navigation
│       │   └── EmptyState.tsx            # No results UI
│       ├── hooks/
│       │   ├── useProductFilters.ts      # URL state management
│       │   ├── useProducts.ts            # Data fetching
│       │   └── useDebounce.ts            # Debounce utility
│       ├── services/
│       │   └── productService.ts         # API calls
│       ├── types/
│       │   └── product.types.ts          # TypeScript interfaces
│       └── utils/
│           ├── urlParams.ts              # URL parsing helpers
│           └── validation.ts             # Input validation
├── shared/
│   ├── components/
│   │   ├── LoadingSpinner.tsx
│   │   ├── ErrorMessage.tsx
│   │   └── SkeletonLoader.tsx
│   └── hooks/
│       └── useDebounce.ts
└── tests/
    └── products/
        ├── ProductPage.test.tsx
        ├── useProductFilters.test.ts
        └── useProducts.test.ts
```

---

## Core Patterns & Best Practices

### 1. Type Definitions

**Why:** Type safety prevents runtime errors, improves IDE autocomplete, and serves as documentation.

```typescript
// types/product.types.ts

export interface Product {
  id: string;
  name: string;
  description: string;
  price: number;
  category: string;
  imageUrl: string;
  inStock: boolean;
  rating: number;
  reviewCount: number;
  createdAt: Date;
}

export interface ProductFilters {
  search: string;
  category: string;
  priceMin: number;
  priceMax: number;
  sortBy: 'relevance' | 'price-asc' | 'price-desc' | 'rating' | 'newest';
  page: number;
  limit: number;
}

export interface ProductsResponse {
  products: Product[];
  totalCount: number;
  totalPages: number;
  currentPage: number;
}

export interface UseProductsReturn {
  products: Product[];
  loading: boolean;
  error: string | null;
  totalPages: number;
  totalCount: number;
  refetch: () => Promise<void>;
}
```

**Best Practice:** Define interfaces at the feature level, not globally. Each feature owns its types.

---

### 2. URL State Management Hook

**Why:** Centralize URL parsing and validation logic. URL is the single source of truth for filters.

```typescript
// hooks/useProductFilters.ts

import { useSearchParams } from 'react-router-dom';
import { useMemo, useCallback } from 'react';
import { ProductFilters } from '../types/product.types';
import { parseNumber, buildSearchParams } from '../utils/urlParams';

const DEFAULT_FILTERS: ProductFilters = {
  search: '',
  category: 'all',
  priceMin: 0,
  priceMax: 10000,
  sortBy: 'relevance',
  page: 1,
  limit: 20
};

// Valid categories - prevents injection of invalid values
const VALID_CATEGORIES = ['all', 'electronics', 'clothing', 'books', 'home', 'sports'];
const VALID_SORT_OPTIONS = ['relevance', 'price-asc', 'price-desc', 'rating', 'newest'] as const;

export const useProductFilters = () => {
  const [searchParams, setSearchParams] = useSearchParams();

  // Parse and validate URL parameters
  const filters = useMemo((): ProductFilters => {
    // Parse numbers with validation
    const priceMin = parseNumber(
      searchParams.get('priceMin'),
      DEFAULT_FILTERS.priceMin,
      0,
      DEFAULT_FILTERS.priceMax
    );
    const priceMax = parseNumber(
      searchParams.get('priceMax'),
      DEFAULT_FILTERS.priceMax,
      0,
      DEFAULT_FILTERS.priceMax
    );
    const page = parseNumber(
      searchParams.get('page'),
      DEFAULT_FILTERS.page,
      1
    );

    // Validate category
    const category = searchParams.get('category') || DEFAULT_FILTERS.category;
    const validCategory = VALID_CATEGORIES.includes(category) 
      ? category 
      : DEFAULT_FILTERS.category;

    // Validate sort option
    const sortBy = searchParams.get('sortBy') || DEFAULT_FILTERS.sortBy;
    const validSortBy = VALID_SORT_OPTIONS.includes(sortBy as any)
      ? sortBy as ProductFilters['sortBy']
      : DEFAULT_FILTERS.sortBy;

    // Sanitize search query
    const search = (searchParams.get('search') || '')
      .slice(0, 100)  // Limit length
      .trim();

    return {
      search,
      category: validCategory,
      priceMin,
      priceMax: Math.max(priceMax, priceMin), // Ensure max >= min
      sortBy: validSortBy,
      page,
      limit: DEFAULT_FILTERS.limit
    };
  }, [searchParams]);

  // Update filters and sync to URL
  const updateFilters = useCallback((updates: Partial<ProductFilters>) => {
    const newFilters = { ...filters, ...updates };
    
    // Build clean URL params (exclude defaults)
    const params = buildSearchParams(newFilters, DEFAULT_FILTERS);
    
    setSearchParams(params, { replace: false }); // Push to history
  }, [filters, setSearchParams]);

  // Clear all filters
  const clearFilters = useCallback(() => {
    setSearchParams({}, { replace: false });
  }, [setSearchParams]);

  // Check if any non-default filters are active
  const hasActiveFilters = useMemo(() => {
    return (
      filters.search !== DEFAULT_FILTERS.search ||
      filters.category !== DEFAULT_FILTERS.category ||
      filters.priceMin !== DEFAULT_FILTERS.priceMin ||
      filters.priceMax !== DEFAULT_FILTERS.priceMax ||
      filters.sortBy !== DEFAULT_FILTERS.sortBy
    );
  }, [filters]);

  return {
    filters,
    updateFilters,
    clearFilters,
    hasActiveFilters
  };
};
```

**Best Practices:**

1. **Validate all URL inputs** - Users can manually edit URLs
2. **Define allowed values** - Whitelist valid categories, sort options
3. **Sanitize strings** - Limit length, trim whitespace
4. **Handle edge cases** - Ensure priceMax >= priceMin
5. **Only include non-default values in URL** - Cleaner URLs
6. **Use useMemo for filters** - Prevents unnecessary re-parsing
7. **Use useCallback for setters** - Stable function references

---

### 3. Data Fetching Hook

**Why:** Separate data fetching logic from UI. Reusable across different components.

```typescript
// hooks/useProducts.ts

import { useState, useEffect, useCallback, useRef } from 'react';
import { ProductFilters, UseProductsReturn, Product } from '../types/product.types';
import { productService } from '../services/productService';

export const useProducts = (filters: ProductFilters): UseProductsReturn => {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [totalPages, setTotalPages] = useState(0);
  const [totalCount, setTotalCount] = useState(0);

  // Track if this is the first load
  const isInitialLoad = useRef(true);

  // AbortController for canceling in-flight requests
  const abortControllerRef = useRef<AbortController | null>(null);

  const fetchProducts = useCallback(async () => {
    // Cancel any pending request
    if (abortControllerRef.current) {
      abortControllerRef.current.abort();
    }

    // Create new abort controller
    const abortController = new AbortController();
    abortControllerRef.current = abortController;

    setLoading(true);
    setError(null);

    try {
      const response = await productService.getProducts(filters, {
        signal: abortController.signal
      });

      // Only update state if request wasn't aborted
      if (!abortController.signal.aborted) {
        setProducts(response.products);
        setTotalPages(response.totalPages);
        setTotalCount(response.totalCount);
        isInitialLoad.current = false;
      }
    } catch (err) {
      // Don't set error state if request was aborted
      if (err instanceof Error && err.name === 'AbortError') {
        return;
      }

      if (!abortController.signal.aborted) {
        const errorMessage = err instanceof Error 
          ? err.message 
          : 'Failed to fetch products';
        setError(errorMessage);
        console.error('Error fetching products:', err);
      }
    } finally {
      if (!abortController.signal.aborted) {
        setLoading(false);
      }
    }
  }, [filters]);

  // Fetch products when filters change
  useEffect(() => {
    fetchProducts();

    // Cleanup: abort pending request on unmount or filter change
    return () => {
      if (abortControllerRef.current) {
        abortControllerRef.current.abort();
      }
    };
  }, [fetchProducts]);

  return {
    products,
    loading,
    error,
    totalPages,
    totalCount,
    refetch: fetchProducts
  };
};
```

**Best Practices:**

1. **Use AbortController** - Cancel pending requests when filters change
2. **Proper error handling** - Distinguish between aborted and failed requests
3. **Loading states** - Show appropriate UI during fetch
4. **Expose refetch** - Allow manual refresh
5. **Check abort signal** - Don't update state for aborted requests
6. **useCallback for fetch** - Stable function reference
7. **Cleanup on unmount** - Prevent memory leaks

**Why AbortController?** If user changes filters rapidly (e.g., typing in search), older requests might complete after newer ones, showing stale data. Aborting prevents this race condition.

---

### 4. Debounce Hook

**Why:** Prevent excessive API calls on rapid user input (e.g., typing in search box).

```typescript
// hooks/useDebounce.ts

import { useState, useEffect } from 'react';

/**
 * Debounces a value by delaying its update
 * @param value - The value to debounce
 * @param delay - Delay in milliseconds (default: 500ms)
 * @returns Debounced value
 */
export const useDebounce = <T,>(value: T, delay: number = 500): T => {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    // Set up timer to update debounced value after delay
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    // Clean up timer if value changes before delay expires
    return () => {
      clearTimeout(timer);
    };
  }, [value, delay]);

  return debouncedValue;
};
```

**Usage:**
```typescript
const ProductPage = () => {
  const { filters, updateFilters } = useProductFilters();
  
  // Debounce search to avoid API call on every keystroke
  const debouncedSearch = useDebounce(filters.search, 500);
  
  // Use debounced search for API call, but raw search for UI
  const { products, loading } = useProducts({
    ...filters,
    search: debouncedSearch  // API gets debounced value
  });
  
  return (
    <SearchBar 
      value={filters.search}  // UI updates immediately
      onChange={(search) => updateFilters({ search, page: 1 })}
    />
  );
};
```

**Why This Works:**
- User types "laptop" (6 characters)
- Without debounce: 6 API calls
- With debounce (500ms): 1 API call (after user stops typing)
- UI still updates immediately for responsive feel

---

### 5. URL Utilities

**Why:** Reusable functions for parsing and building URL parameters.

```typescript
// utils/urlParams.ts

/**
 * Parse string to number with validation
 */
export const parseNumber = (
  value: string | null,
  defaultValue: number,
  min?: number,
  max?: number
): number => {
  if (!value) return defaultValue;

  const parsed = Number(value);

  // Return default if not a valid number
  if (isNaN(parsed)) return defaultValue;

  // Apply min constraint
  if (min !== undefined && parsed < min) return min;

  // Apply max constraint
  if (max !== undefined && parsed > max) return max;

  return parsed;
};

/**
 * Build URL search params, excluding default values
 */
export const buildSearchParams = <T extends Record<string, any>>(
  values: T,
  defaults: T
): Record<string, string> => {
  const params: Record<string, string> = {};

  Object.keys(values).forEach((key) => {
    const value = values[key];
    const defaultValue = defaults[key];

    // Skip if value is default, empty, null, or undefined
    if (
      value === defaultValue ||
      value === '' ||
      value === null ||
      value === undefined
    ) {
      return;
    }

    // Convert to string for URL
    params[key] = String(value);
  });

  return params;
};

/**
 * Parse URL search params to typed object
 */
export const parseSearchParams = <T extends Record<string, any>>(
  searchParams: URLSearchParams,
  defaults: T,
  validators?: Partial<Record<keyof T, (value: any) => any>>
): T => {
  const result = { ...defaults };

  Object.keys(defaults).forEach((key) => {
    const value = searchParams.get(key);
    
    if (value !== null) {
      // Apply validator if provided
      if (validators && validators[key]) {
        result[key] = validators[key]!(value);
      } else {
        // Basic type inference
        if (typeof defaults[key] === 'number') {
          result[key] = parseNumber(value, defaults[key]) as any;
        } else {
          result[key] = value as any;
        }
      }
    }
  });

  return result;
};
```

---

### 6. Product Service (API Layer)

**Why:** Centralize all API calls. Easy to mock for testing. Single place to update if API changes.

```typescript
// services/productService.ts

import { ProductFilters, ProductsResponse } from '../types/product.types';

const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000/api';

interface FetchOptions {
  signal?: AbortSignal;
}

class ProductService {
  /**
   * Fetch products with filters
   */
  async getProducts(
    filters: ProductFilters,
    options?: FetchOptions
  ): Promise<ProductsResponse> {
    // Build query string
    const params = new URLSearchParams({
      search: filters.search,
      category: filters.category,
      priceMin: String(filters.priceMin),
      priceMax: String(filters.priceMax),
      sortBy: filters.sortBy,
      page: String(filters.page),
      limit: String(filters.limit)
    });

    const response = await fetch(`${API_BASE_URL}/products?${params}`, {
      signal: options?.signal,
      headers: {
        'Content-Type': 'application/json'
      }
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return response.json();
  }

  /**
   * Get single product by ID
   */
  async getProductById(id: string): Promise<Product> {
    const response = await fetch(`${API_BASE_URL}/products/${id}`);

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return response.json();
  }

  /**
   * Get available categories
   */
  async getCategories(): Promise<string[]> {
    const response = await fetch(`${API_BASE_URL}/categories`);

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return response.json();
  }
}

export const productService = new ProductService();
```

**Best Practices:**

1. **Class-based service** - Easy to instantiate with different configs
2. **Accept AbortSignal** - Support request cancellation
3. **Proper error handling** - Throw descriptive errors
4. **Type everything** - Input and output types
5. **Environment variables** - Use `VITE_API_URL` for different environments
6. **Single responsibility** - Each method does one thing

---

### 7. Main Component

**Why:** Compose all pieces together. Keep component focused on rendering, delegate logic to hooks.

```typescript
// components/ProductPage.tsx

import React from 'react';
import { useProductFilters } from '../hooks/useProductFilters';
import { useProducts } from '../hooks/useProducts';
import { useDebounce } from '../hooks/useDebounce';
import { FilterPanel } from './filters/FilterPanel';
import { ProductList } from './ProductList';
import { Pagination } from './Pagination';
import { EmptyState } from './EmptyState';
import { LoadingSpinner } from '@/shared/components/LoadingSpinner';
import { ErrorMessage } from '@/shared/components/ErrorMessage';

export const ProductPage: React.FC = () => {
  // Get filter state and updaters from URL
  const { filters, updateFilters, clearFilters, hasActiveFilters } = useProductFilters();

  // Debounce search to reduce API calls
  const debouncedSearch = useDebounce(filters.search, 500);

  // Fetch products with debounced search
  const { products, loading, error, totalPages, totalCount, refetch } = useProducts({
    ...filters,
    search: debouncedSearch
  });

  return (
    <div className="product-page">
      {/* Sidebar with filters */}
      <aside className="product-page__sidebar">
        <div className="filter-header">
          <h2>Filters</h2>
          {hasActiveFilters && (
            <button 
              onClick={clearFilters}
              className="clear-filters-btn"
            >
              Clear All
            </button>
          )}
        </div>

        <FilterPanel 
          filters={filters}
          onUpdateFilters={updateFilters}
          disabled={loading}
        />
      </aside>

      {/* Main content area */}
      <main className="product-page__content">
        {/* Results header */}
        <div className="results-header">
          <div className="results-count">
            {!loading && totalCount > 0 && (
              <p>
                Showing {products.length} of {totalCount} products
                {filters.page > 1 && ` (page ${filters.page})`}
              </p>
            )}
          </div>

          {/* Sort dropdown */}
          <div className="sort-controls">
            <label htmlFor="sort-select">Sort by:</label>
            <select
              id="sort-select"
              value={filters.sortBy}
              onChange={(e) => updateFilters({ 
                sortBy: e.target.value as any, 
                page: 1 
              })}
              disabled={loading}
            >
              <option value="relevance">Relevance</option>
              <option value="price-asc">Price: Low to High</option>
              <option value="price-desc">Price: High to Low</option>
              <option value="rating">Rating</option>
              <option value="newest">Newest</option>
            </select>
          </div>
        </div>

        {/* Loading state */}
        {loading && (
          <div className="loading-container">
            <LoadingSpinner />
          </div>
        )}

        {/* Error state */}
        {error && (
          <ErrorMessage 
            message={error}
            onRetry={refetch}
          />
        )}

        {/* Empty state */}
        {!loading && !error && products.length === 0 && (
          <EmptyState 
            message="No products found"
            description="Try adjusting your filters or search terms"
            onClear={hasActiveFilters ? clearFilters : undefined}
          />
        )}

        {/* Products grid */}
        {!loading && !error && products.length > 0 && (
          <>
            <ProductList products={products} />

            {/* Pagination */}
            {totalPages > 1 && (
              <Pagination
                currentPage={filters.page}
                totalPages={totalPages}
                onPageChange={(page) => updateFilters({ page })}
              />
            )}
          </>
        )}
      </main>
    </div>
  );
};
```

**Best Practices:**

1. **Destructure only what you need** - Makes dependencies clear
2. **Disabled state during loading** - Prevent rapid filter changes
3. **Show appropriate UI for each state** - Loading, error, empty, success
4. **Expose retry functionality** - Let users refetch on error
5. **Clear separation** - Sidebar filters, main content area
6. **Accessibility** - Label form controls, keyboard navigation
7. **Single responsibility** - Component orchestrates, doesn't implement logic

---

### 8. Filter Components

**Why:** Break down complex UI into reusable, testable pieces.

```typescript
// components/filters/SearchBar.tsx

import React, { useId } from 'react';

interface SearchBarProps {
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
  disabled?: boolean;
}

export const SearchBar: React.FC<SearchBarProps> = ({
  value,
  onChange,
  placeholder = 'Search products...',
  disabled = false
}) => {
  const id = useId(); // Generate unique ID for accessibility

  return (
    <div className="search-bar">
      <label htmlFor={id} className="search-bar__label">
        Search
      </label>
      <input
        id={id}
        type="text"
        className="search-bar__input"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder={placeholder}
        disabled={disabled}
        aria-label="Search products"
      />
    </div>
  );
};
```

```typescript
// components/filters/CategoryFilter.tsx

import React, { useId } from 'react';

interface CategoryFilterProps {
  value: string;
  onChange: (category: string) => void;
  disabled?: boolean;
}

const CATEGORIES = [
  { value: 'all', label: 'All Categories' },
  { value: 'electronics', label: 'Electronics' },
  { value: 'clothing', label: 'Clothing' },
  { value: 'books', label: 'Books' },
  { value: 'home', label: 'Home & Garden' },
  { value: 'sports', label: 'Sports' }
];

export const CategoryFilter: React.FC<CategoryFilterProps> = ({
  value,
  onChange,
  disabled = false
}) => {
  const id = useId();

  return (
    <div className="category-filter">
      <label htmlFor={id} className="category-filter__label">
        Category
      </label>
      <select
        id={id}
        className="category-filter__select"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        disabled={disabled}
        aria-label="Filter by category"
      >
        {CATEGORIES.map((category) => (
          <option key={category.value} value={category.value}>
            {category.label}
          </option>
        ))}
      </select>
    </div>
  );
};
```

```typescript
// components/filters/PriceRangeFilter.tsx

import React, { useState, useId } from 'react';

interface PriceRangeFilterProps {
  min: number;
  max: number;
  onChange: (min: number, max: number) => void;
  disabled?: boolean;
}

export const PriceRangeFilter: React.FC<PriceRangeFilterProps> = ({
  min,
  max,
  onChange,
  disabled = false
}) => {
  const minId = useId();
  const maxId = useId();
  
  // Local state for inputs (allows typing freely)
  const [localMin, setLocalMin] = useState(String(min));
  const [localMax, setLocalMax] = useState(String(max));

  // Apply changes on blur or Enter key
  const handleApply = () => {
    const parsedMin = Math.max(0, Number(localMin) || 0);
    const parsedMax = Math.max(parsedMin, Number(localMax) || 10000);
    
    onChange(parsedMin, parsedMax);
  };

  const handleKeyPress = (e: React.KeyboardEvent) => {
    if (e.key === 'Enter') {
      handleApply();
    }
  };

  return (
    <div className="price-range-filter">
      <label className="price-range-filter__label">Price Range</label>
      
      <div className="price-range-filter__inputs">
        <div className="price-input">
          <label htmlFor={minId}>Min</label>
          <input
            id={minId}
            type="number"
            min="0"
            value={localMin}
            onChange={(e) => setLocalMin(e.target.value)}
            onBlur={handleApply}
            onKeyPress={handleKeyPress}
            disabled={disabled}
            aria-label="Minimum price"
          />
        </div>

        <span className="price-separator">-</span>

        <div className="price-input">
          <label htmlFor={maxId}>Max</label>
          <input
            id={maxId}
            type="number"
            min="0"
            value={localMax}
            onChange={(e) => setLocalMax(e.target.value)}
            onBlur={handleApply}
            onKeyPress={handleKeyPress}
            disabled={disabled}
            aria-label="Maximum price"
          />
        </div>
      </div>

      <button
        className="apply-button"
        onClick={handleApply}
        disabled={disabled}
      >
        Apply
      </button>
    </div>
  );
};
```

```typescript
// components/filters/FilterPanel.tsx

import React from 'react';
import { ProductFilters } from '../../types/product.types';
import { SearchBar } from './SearchBar';
import { CategoryFilter } from './CategoryFilter';
import { PriceRangeFilter } from './PriceRangeFilter';

interface FilterPanelProps {
  filters: ProductFilters;
  onUpdateFilters: (updates: Partial<ProductFilters>) => void;
  disabled?: boolean;
}

export const FilterPanel: React.FC<FilterPanelProps> = ({
  filters,
  onUpdateFilters,
  disabled = false
}) => {
  return (
    <div className="filter-panel">
      <SearchBar
        value={filters.search}
        onChange={(search) => onUpdateFilters({ search, page: 1 })}
        disabled={disabled}
      />

      <CategoryFilter
        value={filters.category}
        onChange={(category) => onUpdateFilters({ category, page: 1 })}
        disabled={disabled}
      />

      <PriceRangeFilter
        min={filters.priceMin}
        max={filters.priceMax}
        onChange={(priceMin, priceMax) => 
          onUpdateFilters({ priceMin, priceMax, page: 1 })
        }
        disabled={disabled}
      />
    </div>
  );
};
```

**Best Practices:**

1. **useId() for accessibility** - Unique IDs for label/input association
2. **Controlled components** - Parent controls state
3. **Disabled prop** - Prevent interaction during loading
4. **ARIA labels** - Screen reader support
5. **Local state for inputs** - Allow free typing before applying
6. **Apply on blur/Enter** - Don't fire onChange on every keystroke for price
7. **Reset page to 1** - When filters change, go back to first page

---

### 9. Product List & Card

```typescript
// components/ProductList.tsx

import React from 'react';
import { Product } from '../types/product.types';
import { ProductCard } from './ProductCard';

interface ProductListProps {
  products: Product[];
}

export const ProductList: React.FC<ProductListProps> = ({ products }) => {
  return (
    <div className="product-list">
      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
};
```

```typescript
// components/ProductCard.tsx

import React from 'react';
import { Product } from '../types/product.types';
import { Link } from 'react-router-dom';

interface ProductCardProps {
  product: Product;
}

export const ProductCard: React.FC<ProductCardProps> = ({ product }) => {
  return (
    <article className="product-card">
      <Link to={`/products/${product.id}`} className="product-card__link">
        <div className="product-card__image">
          <img
            src={product.imageUrl}
            alt={product.name}
            loading="lazy"
          />
          {!product.inStock && (
            <span className="out-of-stock-badge">Out of Stock</span>
          )}
        </div>

        <div className="product-card__content">
          <h3 className="product-card__name">{product.name}</h3>
          
          <p className="product-card__price">
            ${product.price.toFixed(2)}
          </p>

          <div className="product-card__rating">
            <span className="rating-stars" aria-label={`Rating: ${product.rating} out of 5`}>
              {renderStars(product.rating)}
            </span>
            <span className="review-count">
              ({product.reviewCount})
            </span>
          </div>

          <p className="product-card__category">
            {product.category}
          </p>
        </div>
      </Link>
    </article>
  );
};

// Helper to render star rating
const renderStars = (rating: number) => {
  const fullStars = Math.floor(rating);
  const hasHalfStar = rating % 1 >= 0.5;
  const emptyStars = 5 - fullStars - (hasHalfStar ? 1 : 0);

  return (
    <>
      {'★'.repeat(fullStars)}
      {hasHalfStar && '⯨'}
      {'☆'.repeat(emptyStars)}
    </>
  );
};
```

**Best Practices:**

1. **Semantic HTML** - Use `<article>` for product cards
2. **Lazy loading images** - `loading="lazy"` for performance
3. **Alt text** - Describe images for accessibility
4. **ARIA labels** - Explain rating to screen readers
5. **Visual indicators** - Show out-of-stock status
6. **Link entire card** - Larger click target
7. **Format prices** - Use `toFixed(2)` for consistency

---

### 10. Pagination Component

```typescript
// components/Pagination.tsx

import React from 'react';

interface PaginationProps {
  currentPage: number;
  totalPages: number;
  onPageChange: (page: number) => void;
  maxVisible?: number; // Max page buttons to show
}

export const Pagination: React.FC<PaginationProps> = ({
  currentPage,
  totalPages,
  onPageChange,
  maxVisible = 5
}) => {
  // Generate array of page numbers to display
  const getPageNumbers = (): (number | string)[] => {
    if (totalPages <= maxVisible) {
      return Array.from({ length: totalPages }, (_, i) => i + 1);
    }

    const pages: (number | string)[] = [];
    const halfVisible = Math.floor(maxVisible / 2);

    let startPage = Math.max(1, currentPage - halfVisible);
    let endPage = Math.min(totalPages, currentPage + halfVisible);

    if (currentPage <= halfVisible) {
      endPage = maxVisible;
    }

    if (currentPage > totalPages - halfVisible) {
      startPage = totalPages - maxVisible + 1;
    }

    if (startPage > 1) {
      pages.push(1);
      if (startPage > 2) pages.push('...');
    }

    for (let i = startPage; i <= endPage; i++) {
      pages.push(i);
    }

    if (endPage < totalPages) {
      if (endPage < totalPages - 1) pages.push('...');
      pages.push(totalPages);
    }

    return pages;
  };

  const pageNumbers = getPageNumbers();

  return (
    <nav className="pagination" aria-label="Pagination">
      <button
        className="pagination__button"
        onClick={() => onPageChange(currentPage - 1)}
        disabled={currentPage === 1}
        aria-label="Go to previous page"
      >
        Previous
      </button>

      <div className="pagination__pages">
        {pageNumbers.map((page, index) => {
          if (page === '...') {
            return (
              <span key={`ellipsis-${index}`} className="pagination__ellipsis">
                ...
              </span>
            );
          }

          const pageNum = page as number;
          const isActive = pageNum === currentPage;

          return (
            <button
              key={pageNum}
              className={`pagination__page ${isActive ? 'active' : ''}`}
              onClick={() => onPageChange(pageNum)}
              disabled={isActive}
              aria-label={`Go to page ${pageNum}`}
              aria-current={isActive ? 'page' : undefined}
            >
              {pageNum}
            </button>
          );
        })}
      </div>

      <button
        className="pagination__button"
        onClick={() => onPageChange(currentPage + 1)}
        disabled={currentPage === totalPages}
        aria-label="Go to next page"
      >
        Next
      </button>
    </nav>
  );
};
```

**Best Practices:**

1. **Smart page display** - Show ellipsis when many pages
2. **Accessible navigation** - Use `<nav>` with proper ARIA labels
3. **Disable current page** - Visual feedback
4. **Keyboard navigation** - All buttons are focusable
5. **Previous/Next buttons** - Easy navigation
6. **aria-current** - Indicate current page to screen readers

---

## Performance Optimization

### 1. Memoization Strategy

```typescript
// Memoize filter parsing (expensive)
const filters = useMemo(() => ({
  // ... parse URL params
}), [searchParams]);

// Memoize derived state
const hasActiveFilters = useMemo(() => {
  return filters.search !== '' || filters.category !== 'all';
}, [filters]);

// Memoize callbacks to prevent child re-renders
const updateFilters = useCallback((updates: Partial<Filters>) => {
  // ... update logic
}, [filters, setSearchParams]);
```

**Why:** useMemo prevents recalculating values on every render. useCallback prevents creating new function references.

### 2. Component Memoization

```typescript
// Memoize ProductCard to prevent unnecessary re-renders
export const ProductCard = React.memo<ProductCardProps>(({ product }) => {
  return (
    <article className="product-card">
      {/* ... */}
    </article>
  );
});

// Only re-render if product object changes
```

**Why:** When parent re-renders (e.g., filters change), child components re-render too. `React.memo` prevents re-render if props haven't changed.

### 3. Virtual Scrolling (For Large Lists)

```typescript
import { FixedSizeList as List } from 'react-window';

export const ProductList: React.FC<{ products: Product[] }> = ({ products }) => {
  return (
    <List
      height={600}
      itemCount={products.length}
      itemSize={300}
      width="100%"
    >
      {({ index, style }) => (
        <div style={style}>
          <ProductCard product={products[index]} />
        </div>
      )}
    </List>
  );
};
```

**Why:** Only render visible items. For 1000 products, only render ~10 visible ones instead of all 1000.

### 4. Image Optimization

```typescript
// Use lazy loading
<img src={product.imageUrl} alt={product.name} loading="lazy" />

// Use modern formats with fallbacks
<picture>
  <source srcSet={product.imageWebp} type="image/webp" />
  <img src={product.imageUrl} alt={product.name} loading="lazy" />
</picture>

// Use responsive images
<img
  srcSet={`
    ${product.imageSmall} 300w,
    ${product.imageMedium} 600w,
    ${product.imageLarge} 1200w
  `}
  sizes="(max-width: 600px) 300px, (max-width: 1200px) 600px, 1200px"
  src={product.imageMedium}
  alt={product.name}
  loading="lazy"
/>
```

### 5. Code Splitting

```typescript
// Lazy load product detail page
const ProductDetailPage = lazy(() => import('./pages/ProductDetailPage'));

// In router
<Route
  path="/products/:id"
  element={
    <Suspense fallback={<LoadingSpinner />}>
      <ProductDetailPage />
    </Suspense>
  }
/>
```

**Why:** Don't load detail page code until user clicks a product. Reduces initial bundle size.

### 6. Request Deduplication

Use libraries like `react-query` or `swr` to automatically deduplicate requests:

```typescript
import { useQuery } from '@tanstack/react-query';

export const useProducts = (filters: ProductFilters) => {
  return useQuery({
    queryKey: ['products', filters],
    queryFn: () => productService.getProducts(filters),
    staleTime: 5 * 60 * 1000, // Cache for 5 minutes
    cacheTime: 10 * 60 * 1000, // Keep in cache for 10 minutes
  });
};
```

**Benefits:**
- Automatic caching
- Background refetching
- Deduplicates identical requests
- Loading/error states handled
- Pagination support built-in

---

## Testing Strategy

### 1. Unit Tests (Hooks)

```typescript
// __tests__/useProductFilters.test.ts

import { renderHook, act } from '@testing-library/react';
import { useProductFilters } from '../hooks/useProductFilters';
import { BrowserRouter } from 'react-router-dom';

const wrapper = ({ children }: { children: React.ReactNode }) => (
  <BrowserRouter>{children}</BrowserRouter>
);

describe('useProductFilters', () => {
  it('should parse URL parameters correctly', () => {
    window.history.pushState({}, '', '/products?category=electronics&page=2');
    
    const { result } = renderHook(() => useProductFilters(), { wrapper });
    
    expect(result.current.filters.category).toBe('electronics');
    expect(result.current.filters.page).toBe(2);
  });

  it('should update filters and sync to URL', () => {
    const { result } = renderHook(() => useProductFilters(), { wrapper });
    
    act(() => {
      result.current.updateFilters({ category: 'books' });
    });
    
    expect(result.current.filters.category).toBe('books');
    expect(window.location.search).toContain('category=books');
  });

  it('should clear filters', () => {
    window.history.pushState({}, '', '/products?category=electronics&page=2');
    
    const { result } = renderHook(() => useProductFilters(), { wrapper });
    
    act(() => {
      result.current.clearFilters();
    });
    
    expect(result.current.filters.category).toBe('all');
    expect(result.current.filters.page).toBe(1);
    expect(window.location.search).toBe('');
  });

  it('should validate invalid URL parameters', () => {
    window.history.pushState({}, '', '/products?category=invalid&page=-5');
    
    const { result } = renderHook(() => useProductFilters(), { wrapper });
    
    expect(result.current.filters.category).toBe('all'); // Falls back to default
    expect(result.current.filters.page).toBe(1); // Falls back to min value
  });
});
```

### 2. Integration Tests (Components)

```typescript
// __tests__/ProductPage.test.tsx

import { render, screen, waitFor, fireEvent } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import { ProductPage } from '../components/ProductPage';
import { productService } from '../services/productService';

// Mock the service
jest.mock('../services/productService');

const mockProducts = [
  { id: '1', name: 'Product 1', price: 100, category: 'electronics' },
  { id: '2', name: 'Product 2', price: 200, category: 'books' }
];

describe('ProductPage', () => {
  beforeEach(() => {
    (productService.getProducts as jest.Mock).mockResolvedValue({
      products: mockProducts,
      totalPages: 1,
      totalCount: 2,
      currentPage: 1
    });
  });

  it('should render products', async () => {
    render(
      <BrowserRouter>
        <ProductPage />
      </BrowserRouter>
    );

    await waitFor(() => {
      expect(screen.getByText('Product 1')).toBeInTheDocument();
      expect(screen.getByText('Product 2')).toBeInTheDocument();
    });
  });

  it('should filter by category', async () => {
    render(
      <BrowserRouter>
        <ProductPage />
      </BrowserRouter>
    );

    const categorySelect = screen.getByLabelText(/category/i);
    
    fireEvent.change(categorySelect, { target: { value: 'books' } });

    await waitFor(() => {
      expect(productService.getProducts).toHaveBeenCalledWith(
        expect.objectContaining({ category: 'books' }),
        expect.anything()
      );
    });
  });

  it('should show loading state', () => {
    render(
      <BrowserRouter>
        <ProductPage />
      </BrowserRouter>
    );

    expect(screen.getByRole('status')).toBeInTheDocument(); // Loading spinner
  });

  it('should show error state', async () => {
    (productService.getProducts as jest.Mock).mockRejectedValue(
      new Error('Failed to fetch')
    );

    render(
      <BrowserRouter>
        <ProductPage />
      </BrowserRouter>
    );

    await waitFor(() => {
      expect(screen.getByText(/failed to fetch/i)).toBeInTheDocument();
    });
  });

  it('should show empty state', async () => {
    (productService.getProducts as jest.Mock).mockResolvedValue({
      products: [],
      totalPages: 0,
      totalCount: 0,
      currentPage: 1
    });

    render(
      <BrowserRouter>
        <ProductPage />
      </BrowserRouter>
    );

    await waitFor(() => {
      expect(screen.getByText(/no products found/i)).toBeInTheDocument();
    });
  });
});
```

### 3. E2E Tests (Playwright/Cypress)

```typescript
// e2e/products.spec.ts (Playwright)

import { test, expect } from '@playwright/test';

test.describe('Product Page', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/products');
  });

  test('should load and display products', async ({ page }) => {
    await expect(page.locator('.product-card')).toHaveCount(20);
  });

  test('should filter by category', async ({ page }) => {
    await page.selectOption('select[aria-label="Filter by category"]', 'electronics');
    
    await page.waitForURL(/category=electronics/);
    
    await expect(page.locator('.product-card')).toHaveCount(10);
  });

  test('should search for products', async ({ page }) => {
    await page.fill('input[aria-label="Search products"]', 'laptop');
    
    // Wait for debounce
    await page.waitForTimeout(600);
    
    await page.waitForURL(/search=laptop/);
    
    await expect(page.locator('.product-card')).toHaveCount(5);
  });

  test('should paginate results', async ({ page }) => {
    await page.click('button[aria-label="Go to page 2"]');
    
    await page.waitForURL(/page=2/);
    
    await expect(page.locator('.pagination__page.active')).toHaveText('2');
  });

  test('should clear filters', async ({ page }) => {
    // Apply filters
    await page.selectOption('select[aria-label="Filter by category"]', 'books');
    await page.fill('input[aria-label="Search products"]', 'test');
    
    // Clear
    await page.click('button:has-text("Clear All")');
    
    await expect(page).toHaveURL('/products');
    await expect(page.locator('.product-card')).toHaveCount(20);
  });
});
```

---

## Common Pitfalls

### ❌ Pitfall 1: Race Conditions

**Problem:** Rapid filter changes cause older requests to complete after newer ones.

```typescript
// BAD: No request cancellation
useEffect(() => {
  fetch(`/api/products?category=${category}`)
    .then(res => res.json())
    .then(setProducts); // Might be stale!
}, [category]);
```

**Solution:** Use AbortController

```typescript
// GOOD: Cancel previous requests
useEffect(() => {
  const controller = new AbortController();
  
  fetch(`/api/products?category=${category}`, {
    signal: controller.signal
  })
    .then(res => res.json())
    .then(setProducts)
    .catch(err => {
      if (err.name !== 'AbortError') {
        setError(err.message);
      }
    });
  
  return () => controller.abort();
}, [category]);
```

### ❌ Pitfall 2: Not Debouncing Search

**Problem:** API call on every keystroke = excessive load

```typescript
// BAD: 6 API calls for "laptop"
<input onChange={(e) => updateFilters({ search: e.target.value })} />
```

**Solution:** Debounce the search value

```typescript
// GOOD: 1 API call after user stops typing
const debouncedSearch = useDebounce(filters.search, 500);
const { products } = useProducts({ ...filters, search: debouncedSearch });
```

### ❌ Pitfall 3: Not Validating URL Params

**Problem:** Users can manually edit URLs with invalid values

```
/products?category=HACKER_INJECTION&page=-999&priceMin=INVALID
```

**Solution:** Validate and sanitize all URL inputs

```typescript
const parseNumber = (value: string | null, defaultValue: number, min?: number, max?: number) => {
  const parsed = Number(value);
  if (isNaN(parsed)) return defaultValue;
  if (min !== undefined && parsed < min) return min;
  if (max !== undefined && parsed > max) return max;
  return parsed;
};

const category = VALID_CATEGORIES.includes(categoryParam) 
  ? categoryParam 
  : 'all';
```

### ❌ Pitfall 4: Not Resetting Page on Filter Change

**Problem:** User is on page 5, changes filter, sees empty results (no page 5 for new filter)

```typescript
// BAD: Keep page number when filters change
updateFilters({ category: 'books' }); // Still on page 5!
```

**Solution:** Reset to page 1 when filters change

```typescript
// GOOD: Reset page when filters change
updateFilters({ category: 'books', page: 1 });
```

### ❌ Pitfall 5: Storing Debounced Value in URL

**Problem:** URL updates on every keystroke after debounce delay

```typescript
// BAD: URL changes during typing
const debouncedSearch = useDebounce(filters.search, 500);
updateFilters({ search: debouncedSearch });
```

**Solution:** Store raw value in URL, debounce only for API

```typescript
// GOOD: URL updates immediately, API waits
<SearchBar 
  value={filters.search}  // Raw value in URL
  onChange={(search) => updateFilters({ search })}
/>

const debouncedSearch = useDebounce(filters.search, 500);
const { products } = useProducts({ ...filters, search: debouncedSearch });
```

### ❌ Pitfall 6: Memory Leaks from Abandoned Requests

**Problem:** Component unmounts but setState still called

```typescript
// BAD: Memory leak if component unmounts during fetch
useEffect(() => {
  fetch('/api/products')
    .then(res => res.json())
    .then(setProducts); // Error if unmounted!
}, []);
```

**Solution:** Check if mounted or use AbortController

```typescript
// GOOD: Abort on unmount
useEffect(() => {
  const controller = new AbortController();
  
  fetch('/api/products', { signal: controller.signal })
    .then(res => res.json())
    .then(data => {
      if (!controller.signal.aborted) {
        setProducts(data);
      }
    });
  
  return () => controller.abort();
}, []);
```

---

## Advanced Patterns

### 1. Optimistic Updates

Update UI immediately, rollback if API fails:

```typescript
const deleteProduct = async (productId: string) => {
  // Optimistically remove from UI
  const previousProducts = products;
  setProducts(prev => prev.filter(p => p.id !== productId));
  
  try {
    await productService.deleteProduct(productId);
  } catch (error) {
    // Rollback on error
    setProducts(previousProducts);
    showError('Failed to delete product');
  }
};
```

### 2. Infinite Scroll

Load more products as user scrolls:

```typescript
const useInfiniteProducts = (filters: ProductFilters) => {
  const [products, setProducts] = useState<Product[]>([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);
  
  const loadMore = async () => {
    const response = await productService.getProducts({ ...filters, page });
    
    setProducts(prev => [...prev, ...response.products]);
    setPage(prev => prev + 1);
    setHasMore(response.currentPage < response.totalPages);
  };
  
  useEffect(() => {
    // Reset on filter change
    setProducts([]);
    setPage(1);
    loadMore();
  }, [filters]);
  
  return { products, loadMore, hasMore };
};

// Component with Intersection Observer
const ProductPage = () => {
  const { products, loadMore, hasMore } = useInfiniteProducts(filters);
  const observerRef = useRef<IntersectionObserver>();
  const lastProductRef = useCallback((node: HTMLElement | null) => {
    if (observerRef.current) observerRef.current.disconnect();
    
    observerRef.current = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting && hasMore) {
        loadMore();
      }
    });
    
    if (node) observerRef.current.observe(node);
  }, [hasMore, loadMore]);
  
  return (
    <>
      {products.map((product, index) => (
        <ProductCard
          key={product.id}
          product={product}
          ref={index === products.length - 1 ? lastProductRef : null}
        />
      ))}
    </>
  );
};
```

### 3. Faceted Search with Counts

Show count of products per filter option:

```typescript
interface FacetCounts {
  categories: Record<string, number>;
  priceRanges: Record<string, number>;
}

const CategoryFilter = ({ counts }: { counts: Record<string, number> }) => {
  return (
    <div>
      {CATEGORIES.map(cat => (
        <label key={cat.value}>
          <input type="checkbox" value={cat.value} />
          {cat.label} ({counts[cat.value] || 0})
        </label>
      ))}
    </div>
  );
};
```

### 4. Query String Sync with React Query

```typescript
import { useQuery } from '@tanstack/react-query';

const useProducts = (filters: ProductFilters) => {
  return useQuery({
    queryKey: ['products', filters],
    queryFn: () => productService.getProducts(filters),
    keepPreviousData: true, // Show old data while loading new
    staleTime: 30000, // Cache for 30 seconds
  });
};
```

### 5. SSR/SSG with Next.js

```typescript
// pages/products/index.tsx

export async function getServerSideProps(context) {
  const filters = parseFiltersFromQuery(context.query);
  
  const products = await productService.getProducts(filters);
  
  return {
    props: {
      initialProducts: products,
      initialFilters: filters
    }
  };
}

const ProductPage = ({ initialProducts, initialFilters }) => {
  // Hydrate with initial data, then fetch client-side on filter changes
};
```

---

## Styling Best Practices

### 1. CSS Modules

```typescript
// ProductCard.module.css
.card {
  border: 1px solid var(--border-color);
  border-radius: 8px;
  padding: 16px;
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-4px);
}

// Component
import styles from './ProductCard.module.css';

export const ProductCard = ({ product }) => (
  <div className={styles.card}>
    {/* ... */}
  </div>
);
```

### 2. Responsive Grid

```css
.product-list {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 24px;
  padding: 24px;
}

@media (max-width: 768px) {
  .product-list {
    grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
    gap: 16px;
    padding: 16px;
  }
}
```

### 3. Loading Skeletons

```css
@keyframes shimmer {
  0% { background-position: -1000px 0; }
  100% { background-position: 1000px 0; }
}

.skeleton {
  background: linear-gradient(
    90deg,
    #f0f0f0 0%,
    #e0e0e0 50%,
    #f0f0f0 100%
  );
  background-size: 1000px 100%;
  animation: shimmer 2s infinite;
}
```

---

## Deployment Checklist

- [ ] Environment variables configured (API_URL, etc.)
- [ ] Error boundaries implemented
- [ ] Analytics tracking added
- [ ] SEO meta tags for product pages
- [ ] Sitemap generation for products
- [ ] Image optimization (WebP, lazy loading)
- [ ] Bundle size analyzed and optimized
- [ ] Lighthouse score > 90
- [ ] Accessibility audit passed (WAVE, axe)
- [ ] Cross-browser testing completed
- [ ] Mobile responsiveness verified
- [ ] Loading states for all async operations
- [ ] Error states with retry options
- [ ] Empty states with helpful messaging
- [ ] Rate limiting handled gracefully
- [ ] CORS configured properly
- [ ] Security headers set (CSP, etc.)

---

## Summary

This production-ready product page implementation follows these principles:

1. **URL as Single Source of Truth** - Shareable, bookmarkable, SSR-friendly
2. **Server-Side Filtering** - Scalable for large datasets
3. **Debouncing** - Reduce API calls for search
4. **Request Cancellation** - Prevent race conditions
5. **Validation** - Never trust user input (including URLs)
6. **Separation of Concerns** - Hooks for logic, components for UI
7. **Type Safety** - TypeScript everywhere
8. **Accessibility** - ARIA labels, keyboard navigation, semantic HTML
9. **Performance** - Memoization, lazy loading, code splitting
10. **Testing** - Unit, integration, and E2E tests
11. **Error Handling** - Graceful degradation, retry mechanisms
12. **User Experience** - Loading states, empty states, clear feedback

By following these patterns, you'll build a scalable, maintainable, and performant product listing page that works well for both users and developers.

---

## Additional Resources

- [React Router Documentation](https://reactrouter.com/)
- [TanStack Query (React Query)](https://tanstack.com/query/latest)
- [React Testing Library](https://testing-library.com/react)
- [Playwright E2E Testing](https://playwright.dev/)
- [Web Vitals](https://web.dev/vitals/)
- [WCAG Accessibility Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
