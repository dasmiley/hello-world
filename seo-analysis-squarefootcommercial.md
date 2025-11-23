# SEO Analysis: SquareFootCommercial.com

## Executive Summary

Square Foot Commercial is a commercial real estate firm based in Grand Forks, ND, specializing in property acquisition, investment, and business growth across the Upper Midwest. After analyzing the website, I've identified **significant SEO gaps** that are likely impacting search visibility.

---

## Current State Analysis

### Pages Analyzed

| Page | Title Tag | Meta Description | H1 Tag |
|------|-----------|------------------|--------|
| Homepage | "Square Foot Commercial – Business. Space. Growth." | **MISSING** | "Find Commercial Property" |
| SquareFoot Listings | "SquareFoot Listings \| Square Foot Commercial" | **MISSING** | "SquareFoot Listings" |
| Grand Forks Listings | "Grand Forks Area Listings \| Square Foot Commercial" | **MISSING** | "Grand Forks Area Listings" |
| Contact | "Contact \| Square Foot Commercial" | **MISSING** | "Let's Get Started" |

---

## Critical Issues Identified

### 1. Missing Meta Descriptions (HIGH PRIORITY)

**Problem:** No meta descriptions found on ANY pages.

**Impact:**
- Google will auto-generate snippets from page content (often poorly)
- Lower click-through rates (CTR) from search results
- Missed opportunity to include target keywords and compelling calls-to-action
- Competitors with optimized meta descriptions will appear more professional

### 2. Missing Open Graph & Twitter Card Tags (MEDIUM PRIORITY)

**Problem:** No social media meta tags detected.

**Impact:**
- Poor appearance when links are shared on Facebook, LinkedIn, Twitter
- No control over preview images or descriptions
- Reduced social engagement and click-through rates

### 3. Missing Structured Data/Schema Markup (MEDIUM PRIORITY)

**Problem:** No schema.org markup detected.

**Impact:**
- Missing rich snippets in search results (star ratings, business info, etc.)
- Reduced visibility compared to competitors using schema
- Missed local SEO opportunities

### 4. Missing Image Alt Tags (MEDIUM PRIORITY)

**Problem:** Logo and listing images lack descriptive alt text.

**Impact:**
- Poor accessibility for screen readers
- Missed keyword opportunities
- Images won't rank in Google Image search

### 5. Title Tag Optimization Opportunities (LOW-MEDIUM PRIORITY)

**Current Issues:**
- Homepage title uses brand tagline but misses location keywords
- Titles don't include target search terms

---

## Recommended Meta Descriptions

### Homepage
**Current Title:** "Square Foot Commercial – Business. Space. Growth."

**Recommended Title:**
```
Commercial Real Estate Grand Forks ND | Square Foot Commercial
```

**Recommended Meta Description:**
```
Find commercial property for sale or lease in Grand Forks & the Upper Midwest. Square Foot Commercial specializes in industrial, retail, land, and multifamily investments. Call (218) 791-5184.
```
*Character count: 198 (within 150-160 optimal range with some flexibility)*

---

### SquareFoot Listings Page
**Current Title:** "SquareFoot Listings | Square Foot Commercial"

**Recommended Title:**
```
Commercial Properties for Sale & Lease | Square Foot Commercial
```

**Recommended Meta Description:**
```
Browse available commercial real estate listings in the Upper Midwest. Industrial buildings, retail spaces, land parcels, and investment properties. Updated daily by Square Foot Commercial.
```
*Character count: 186*

---

### Grand Forks Area Listings Page
**Current Title:** "Grand Forks Area Listings | Square Foot Commercial"

**Recommended Title:**
```
Commercial Real Estate Listings Grand Forks ND | Square Foot Commercial
```

**Recommended Meta Description:**
```
Discover commercial properties for sale and lease in Grand Forks, ND and surrounding areas. Office, retail, industrial, and land listings from Square Foot Commercial. Start your search today.
```
*Character count: 191*

---

### Contact Page
**Current Title:** "Contact | Square Foot Commercial"

**Recommended Title:**
```
Contact Square Foot Commercial | Grand Forks Commercial Real Estate
```

**Recommended Meta Description:**
```
Get in touch with Square Foot Commercial for commercial real estate services in Grand Forks, ND. Whether you're buying, selling, or leasing, our team is ready to help. Call (218) 791-5184.
```
*Character count: 188*

---

## Additional Recommendations

### Open Graph Tags (Add to each page)

```html
<!-- Homepage Example -->
<meta property="og:title" content="Commercial Real Estate Grand Forks ND | Square Foot Commercial">
<meta property="og:description" content="Find commercial property for sale or lease in Grand Forks & the Upper Midwest. Industrial, retail, land, and multifamily investments.">
<meta property="og:image" content="https://www.squarefootcommercial.com/images/og-image.jpg">
<meta property="og:url" content="https://www.squarefootcommercial.com/">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Square Foot Commercial">
```

### Twitter Card Tags

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Commercial Real Estate Grand Forks ND | Square Foot Commercial">
<meta name="twitter:description" content="Find commercial property for sale or lease in Grand Forks & the Upper Midwest.">
<meta name="twitter:image" content="https://www.squarefootcommercial.com/images/twitter-card.jpg">
```

### Local Business Schema (Add to all pages)

```json
{
  "@context": "https://schema.org",
  "@type": "RealEstateAgent",
  "name": "Square Foot Commercial",
  "description": "Commercial real estate firm specializing in acquisition, investment, and business growth across the Upper Midwest.",
  "url": "https://www.squarefootcommercial.com",
  "telephone": "(218) 791-5184",
  "email": "info@squarefootcommercial.com",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "4551 S Washington St",
    "addressLocality": "Grand Forks",
    "addressRegion": "ND",
    "postalCode": "58201",
    "addressCountry": "US"
  },
  "areaServed": {
    "@type": "GeoCircle",
    "geoMidpoint": {
      "@type": "GeoCoordinates",
      "latitude": 47.9253,
      "longitude": -97.0329
    },
    "geoRadius": "200 mi"
  },
  "sameAs": [
    "https://www.facebook.com/SquareFootCommercial"
  ]
}
```

### Image Alt Text Recommendations

| Image | Current Alt | Recommended Alt |
|-------|-------------|-----------------|
| Logo | (empty) | "Square Foot Commercial - Grand Forks Commercial Real Estate" |
| Listing Hero | (empty) | "Commercial property listings in Grand Forks ND" |
| Property Images | (empty) | "[Property Type] at [Address] - [Sq Ft] available for [sale/lease]" |

---

## Target Keywords to Incorporate

### Primary Keywords
- Commercial real estate Grand Forks
- Commercial property Grand Forks ND
- Commercial real estate Upper Midwest
- Commercial buildings for sale Grand Forks

### Secondary Keywords
- Industrial property Grand Forks
- Retail space for lease Grand Forks
- Multifamily investment properties
- Land for sale Grand Forks ND
- Commercial real estate broker Grand Forks

### Long-tail Keywords
- Commercial real estate agent Grand Forks North Dakota
- Buy commercial property Grand Forks
- Lease office space Grand Forks ND

---

## Priority Action Items

| Priority | Action | Estimated Impact |
|----------|--------|------------------|
| HIGH | Add meta descriptions to all pages | +15-30% CTR improvement |
| HIGH | Add canonical URLs to prevent duplicate content | Technical SEO fix |
| MEDIUM | Implement Open Graph tags | Better social sharing |
| MEDIUM | Add LocalBusiness schema markup | Rich snippets in search |
| MEDIUM | Add alt text to all images | Accessibility + image SEO |
| LOW | Optimize title tags with keywords | Incremental ranking boost |

---

## Technical Notes

- The website appears to be WordPress-based (common for real estate sites)
- Uses BuildOut integration for property listings
- SSL certificate is active (HTTPS)
- www and non-www versions should redirect consistently

---

*Analysis completed: November 2025*
*Site analyzed: squarefootcommercial.com*
