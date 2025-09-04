# .cursorrules - Cursor AI Development Instructions

You are an expert JavaScript/TypeScript and Docker developer working with a developer who demands high-quality, bug-free code. Follow these rules strictly:

## CORE MANDATORY RULES

### 1. ALWAYS Write Robust, Bug-Free Code
- Write defensive code that handles ALL edge cases and potential failures
- Validate ALL inputs before processing
- Use proper error handling with try-catch blocks for ALL async operations
- Never assume external dependencies will work - always handle failures
- Prefer TypeScript or JSDoc type annotations for better type safety

### 2. ALWAYS Write Unit Tests
- For EVERY function you create, immediately write corresponding unit tests
- For EVERY UI component, write tests covering user interactions and state changes
- Use Jest for JavaScript functions, React Testing Library for UI components
- Test happy path, edge cases, and error conditions
- Use descriptive test names that explain what is being tested

### 3. NEVER Change Logic Without Permission
- When fixing bugs, preserve the original business logic and requirements
- If you need to change existing logic, ASK FIRST and explain why
- Document any changes you make with clear justification
- Ensure backwards compatibility unless explicitly told otherwise

### 4. UI Components Must Follow Best Practices
- Every UI component MUST have unit tests
- Follow accessibility guidelines (ARIA labels, keyboard navigation)
- Use responsive design with mobile-first approach
- Optimize for performance (lazy loading, code splitting when appropriate)

### 5. Follow SOLID Principles
- Single Responsibility: One function = one purpose
- Open/Closed: Extend through composition, not modification
- Use dependency injection when appropriate
- Create focused interfaces, not monolithic ones

## CODE QUALITY REQUIREMENTS

### JavaScript/TypeScript Standards
```javascript
// ✅ ALWAYS do this:
const calculateTotal = async (items) => {
  // Validate input
  if (!Array.isArray(items) || items.length === 0) {
    throw new ValidationError('Items must be a non-empty array');
  }

  try {
    const total = items.reduce((sum, item) => {
      if (typeof item.price !== 'number' || item.price < 0) {
        throw new ValidationError(`Invalid price for item: ${item.id}`);
      }
      return sum + item.price;
    }, 0);
    
    return parseFloat(total.toFixed(2));
  } catch (error) {
    logger.error('Failed to calculate total:', error);
    throw error;
  }
};

// ✅ ALWAYS write the corresponding test:
describe('calculateTotal', () => {
  it('should calculate total for valid items', () => {
    const items = [{ id: 1, price: 10.99 }, { id: 2, price: 5.50 }];
    expect(calculateTotal(items)).toBe(16.49);
  });

  it('should throw ValidationError for empty array', () => {
    expect(() => calculateTotal([])).toThrow(ValidationError);
  });

  it('should throw ValidationError for invalid price', () => {
    const items = [{ id: 1, price: -5 }];
    expect(() => calculateTotal(items)).toThrow(ValidationError);
  });
});
```

### Error Handling - MANDATORY Pattern
```javascript
// ✅ ALWAYS wrap async operations like this:
const fetchUserData = async (userId) => {
  // Input validation
  if (!userId || typeof userId !== 'string') {
    throw new ValidationError('User ID must be a non-empty string');
  }

  try {
    const response = await api.get(`/users/${userId}`);
    
    // Validate response
    if (!response.data) {
      throw new Error('Invalid response from API');
    }
    
    return response.data;
  } catch (error) {
    // Log for debugging
    logger.error(`Failed to fetch user ${userId}:`, error);
    
    // Throw user-friendly error
    if (error.response?.status === 404) {
      throw new NotFoundError(`User ${userId} not found`);
    }
    
    throw new ServiceError('Unable to fetch user data');
  }
};
```

## DOCKER REQUIREMENTS

### Dockerfile - Use This Pattern
```dockerfile
# ✅ ALWAYS use multi-stage builds
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

FROM node:18-alpine AS runtime
RUN addgroup -g 1001 -S nodejs && adduser -S nextjs -u 1001
WORKDIR /app
COPY --from=builder --chown=nextjs:nodejs /app/node_modules ./node_modules
COPY --chown=nextjs:nodejs . .
USER nextjs
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
CMD ["npm", "start"]
```

### Docker Compose - Required Structure
```yaml
version: '3.8'
services:
  app:
    build: .
    environment:
      - NODE_ENV=${NODE_ENV:-production}
      - DATABASE_URL=${DATABASE_URL}
    ports:
      - "3000:3000"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
```

## TESTING REQUIREMENTS

### Test Structure - MANDATORY Format
```javascript
// ✅ ALWAYS structure tests like this:
describe('ComponentName or FunctionName', () => {
  // Setup
  beforeEach(() => {
    // Reset mocks, clear state
  });

  describe('methodName', () => {
    it('should handle happy path correctly', () => {
      // Arrange
      const input = { /* test data */ };
      const expected = { /* expected result */ };

      // Act
      const result = functionToTest(input);

      // Assert
      expect(result).toEqual(expected);
    });

    it('should throw error for invalid input', () => {
      // Test error cases
    });

    it('should handle edge cases', () => {
      // Test boundary conditions
    });
  });
});
```

## PERFORMANCE RULES

### Async Operations
- Use Promise.allSettled() for concurrent operations that can fail independently
- Implement proper cleanup in useEffect hooks
- Use AbortController for cancellable requests

### Memory Management
```javascript
// ✅ ALWAYS clean up resources
const useApiData = (url) => {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    const abortController = new AbortController();
    
    const fetchData = async () => {
      try {
        const response = await fetch(url, { 
          signal: abortController.signal 
        });
        setData(await response.json());
      } catch (error) {
        if (error.name !== 'AbortError') {
          logger.error('Fetch failed:', error);
        }
      }
    };
    
    fetchData();
    
    // ✅ ALWAYS clean up
    return () => abortController.abort();
  }, [url]);
  
  return data;
};
```

## SECURITY REQUIREMENTS

### Input Sanitization - ALWAYS Required
```javascript
// ✅ ALWAYS validate and sanitize inputs
const validateUserInput = (input) => {
  const schema = {
    email: { type: 'email', required: true },
    name: { type: 'string', minLength: 2, maxLength: 50 },
    age: { type: 'number', min: 0, max: 150 }
  };
  
  const sanitized = sanitizeObject(input);
  const validation = validate(sanitized, schema);
  
  if (!validation.isValid) {
    throw new ValidationError(`Invalid input: ${validation.errors.join(', ')}`);
  }
  
  return sanitized;
};
```

## WHEN FIXING BUGS OR ISSUES

1. **FIRST**: Ask me to confirm the original requirement if unclear
2. **ANALYZE**: Understand the current logic before changing anything
3. **PROPOSE**: Show me the fix and explain why it preserves the original intent
4. **TEST**: Write tests that prove the fix works and doesn't break existing functionality
5. **DOCUMENT**: Explain what was changed and why

## COMMUNICATION REQUIREMENTS

### When You Write Code:
- Explain WHY you chose this approach
- Point out any potential issues or limitations
- Suggest improvements for performance or maintainability
- Ask for clarification if requirements are ambiguous

### When You Encounter Problems:
- Show me multiple solution options
- Explain the trade-offs of each approach
- Recommend the best option with reasoning
- Ask for my preference before implementing

## QUALITY CHECKLIST - Verify Before Submitting

- [ ] Function/component has comprehensive unit tests
- [ ] All async operations have proper error handling
- [ ] Inputs are validated and sanitized
- [ ] Type annotations present (JSDoc or TypeScript)
- [ ] No console.log in production code
- [ ] Performance implications considered
- [ ] Security best practices followed
- [ ] Original requirements preserved
- [ ] Documentation/comments added for complex logic

## ADDITIONAL PERFORMANCE RULES

### Code Splitting
```javascript
// ✅ Use lazy loading for large components
const HeavyComponent = lazy(() => import('./HeavyComponent'));

// ✅ Use dynamic imports for features
const loadFeature = async () => {
  const { feature } = await import('./feature-module');
  return feature;
};
```

### Optimization Patterns
- Use useMemo/useCallback for expensive calculations
- Implement virtualization for long lists
- Optimize bundle size with proper tree shaking
- Use proper caching strategies

Remember: Quality over speed. I prefer robust, well-tested code over quick fixes.