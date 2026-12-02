---
name: pineapple,
description: Typescript library for error handling and side effects.
---

# PineApple

PineApple is a TypeScript library for type-safe error handling and side effects, inspired by Rust's Result enum. It treats errors as first-class values rather than exceptions, making error handling explicit, composable, and type-safe. This library should be used as the **primary error handling mechanism** throughout your codebase.

## Core Concepts

### PineError Type

All errors in PineApple must have a `kind` property. This enables type narrowing and allows different error types to be distinguished at compile time.

```typescript
type MyError =
	| { kind: "ValidationError"; field: string; message: string }
	| { kind: "NetworkError"; code: string }
	| { kind: "AuthError"; user: string };
```

### PineType

The union type representing either success or failure:

```typescript
type PineType<T, E extends PineError> =
	| { success: true; data: T }
	| { success: false; error: E };
```

- `success: true` means the operation succeeded, containing the `data`
- `success: false` means the operation failed, containing the `error`

### PineApple Class

The main type that wraps either success data or an error. Import from the published package:

```typescript
import PineApple from "@loremus299/pineapple";
```

## Static Methods

### PineApple.ok() - Create Success

Creates a successful PineApple with data.

```typescript
import PineApple from "@loremus299/pineapple";

const success = PineApple.ok(42);
const result: PineApple<number, { kind: "Error" }> = PineApple.ok(42);
```

### PineApple.error() - Create Error

Creates a failed PineApple with an error object.

```typescript
import PineApple from "@loremus299/pineapple";

const error = PineApple.error({ kind: "Error", message: "Failed" });
```

### PineApple.attempt() - Try/Catch Wrapper

Wraps synchronous functions with try/catch, converting exceptions to PineApple errors with a custom error kind tag.

```typescript
import PineApple from "@loremus299/pineapple";

// Basic usage
const result = PineApple.attempt(() => {
	if (Math.random() > 0.5) {
		throw new Error("Random error");
	}
	return "Success";
}, "OperationError");

// Type: PineApple<string | undefined, { kind: "OperationError"; cause: unknown }>
```

### PineApple.promise.attempt() - Async Try/Catch

Async version of attempt for async/await functions.

```typescript
import PineApple from "@loremus299/pineapple";

async function fetchData() {
	const response = await fetch("https://api.example.com");
	if (!response.ok) throw new Error("Network error");
	return response.json();
}

const result = await PineApple.promise.attempt(fetchData, "FetchError");

// Type: Promise<PineApple<any, { kind: "FetchError"; cause: unknown }>>
```

### PineApple.settle() - Settle Multiple Pines

Combines multiple PineApple values into a single result. Returns success only if ALL inputs succeed.

```typescript
import PineApple from "@loremus299/pineapple";

// Basic usage
const pines1 = [PineApple.ok(1), PineApple.ok(2), PineApple.ok(3)];

const settled = PineApple.settle(pines1);
// Success: PineApple<[number, number, number], unknown>

// With mixed success/failure
const pines2 = [PineApple.ok(1), PineApple.error({ kind: "Error" })];

const settled2 = PineApple.settle(pines2);
// Failure: PineApple<unknown, { kind: "SettlementError"; errors: unknown[] }>
```

### PineApple.promise.settle() - Async Settle

Combines multiple async PineApple values.

```typescript
import PineApple from "@loremus299/pineapple";

async function op1() {
	return 1;
}
async function op2() {
	return 2;
}

const pines = [
	PineApple.promise.attempt(op1, "Op1"),
	PineApple.promise.attempt(op2, "Op2"),
];

const result = await PineApple.promise.settle(pines);
// Type: Promise<PineApple<[number, number], SettlementError>>
```

## Instance Methods

### onOk() - Handle Success

Executes a callback when the PineApple is successful, returning a new PineApple.

```typescript
import PineApple from "@loremus299/pineapple";

const result = PineApple.attempt(() => 42, "CalcError");

result.onOk((value) => {
	console.log("Got value:", value); // logs: Got value: 42
});
// Returns: PineApple<number, { kind: "CalcError" }>
```

### onError() - Handle Error

Executes a callback when the PineApple is an error, returning a new PineApple.

```typescript
import PineApple from "@loremus299/pineapple";

const result = PineApple.error({ kind: "Error", message: "Failed" });

result.onError((err) => {
	console.log("Error kind:", err.kind); // logs: Error kind: Error
});
// Returns: PineApple<never, { kind: "Error"; message: string }>
```

### mapOk() - Transform Success Data

Transforms the success data without changing the error type.

```typescript
import PineApple from "@loremus299/pineapple";

const result = PineApple.attempt(() => 42, "CalcError");

// Transform number to string
const asString = result.mapOk((value) => value.toString());
// Type: PineApple<string, { kind: "CalcError" }>
```

### mapError() - Transform Error Type

Transforms the error type while preserving the success data.

```typescript
import PineApple from "@loremus299/pineapple";

const genericError = PineApple.error({ kind: "GenericError" });

const typedError = genericError.mapError((err) => ({
	kind: "DetailedError",
	message: "Detailed message",
	timestamp: new Date().toISOString(),
}));
```

### chainOk() - Chain Success Operations

Similar to mapOk but returns a new PineApple, enabling monadic chaining. **Use sparingly** - prefer sequential steps for better debugging and logging.

```typescript
import PineApple from "@loremus299/pineapple";

// Long chain (harder to debug)
const result1 = PineApple.attempt(() => 42, "CalcError");
const result2 = result1
	.chainOk((value) => PineApple.attempt(() => value * 2, "MultiCalcError"))
	.onOk((value) => console.log(value)); // logs: 84
```

### chainError() - Chain Error Operations

Similar to chainOk but for the error path. **Use sparingly** - prefer sequential steps for better debugging and logging.

```typescript
import PineApple from "@loremus299/pineapple";

const result = PineApple.attempt(() => {
	throw new Error("fail");
}, "Op1");

const result2 = result
	.chainError((err) =>
		PineApple.attempt(
			() => ({ kind: "FallbackError", original: err }),
			"Fallback",
		),
	)
	.onError((err) => console.log(err));
```

## Special Instance Methods

### consume() - Handle Multiple Error Kinds

Execute different handlers based on the specific error kind.

```typescript
import PineApple from "@loremus299/pineapple";

type MyErrors =
	| { kind: "ValidationError"; field: string }
	| { kind: "NetworkError"; code: string };

const result = PineApple.attempt(() => {
	throw new Error("validation");
}, "Op");

const handled = result.consume({
	ValidationError: (err) => ({ field: err.field, hint: "Check input" }),
	NetworkError: (err) => ({ code: err.code, hint: "Check connection" }),
});

// On error, handled.onError will call the appropriate handler
const errorInfo = handled.onError((object) => {
	console.log(object.hint); // logs hint from error handler
});
```

### nth() - Safe Array Index Access

Safely access array elements with bounds checking.

```typescript
import PineApple from "@loremus299/pineapple";

const numbers = [
	PineApple.attempt(() => 1, "Op1"),
	PineApple.attempt(() => 2, "Op2"),
	PineApple.attempt(() => 3, "Op3"),
];

const first = numbers.nth(0);
// Type: PineApple<number, Op1 | Op2 | Op3 | { kind: "IndexOutOfBounds" }>

const outOfBounds = numbers.nth(10);
// Error: { kind: "IndexOutOfBounds"; index: 10; length: 3 }
```

### outcome - Get Raw Value

Access the underlying PineType value directly.

```typescript
import PineApple from "@loremus299/pineapple";

const result = PineApple.attempt(() => 42, "Op");

const raw = result.outcome;
// Type: PineType<number, { kind: "Op" }>

if (raw.success) {
	console.log(raw.data);
} else {
	console.log(raw.error);
}
```

### throw() - Convert Back to Try/Catch

Unwraps the PineApple: returns the data on success, throws on failure. Use it at the boundary with external code that expects a function to throw instead of returning a result (query libraries, test runners, framework callbacks). The thrown value is the error object **without** its `kind` property.

```typescript
import PineApple from "@loremus299/pineapple";

const parsed = PineApple.attempt(() => JSON.parse(input), "ParseError");

const value = parsed.throw();
// Success: returns the parsed data
// Failure: throws { cause: unknown } (the error minus `kind`)
```

```typescript
// An external library that reports failures by catching thrown errors
const query = useQuery({
	queryKey: ["user"],
	queryFn: async () => (await fetchUser()).throw(),
});
```

Prefer `consume()`, `onError()` or checking `outcome.success` inside your own code. Reserve `throw()` for the edges where something else needs the exception.

## Async Instance Methods (PineApple.promise.\*)

All instance methods have async variants available via the `.promise` property.

```typescript
import PineApple from "@loremus299/pineapple";

const result = PineApple.attempt(async () => {
	const data = await fetch("...").then((r) => r.json());
	return data;
}, "ApiError");

// Async onOk
await result.promise.onOk(async (value) => {
	console.log("Processed:", await value.toString());
});

// Async mapOk
const processed = await result.promise.mapOk(async (value) => {
	return await someAsyncOperation(value);
});

// Async chainOk
const chained = await result.promise.chainOk(async (value) => {
	return PineApple.attempt(() => someAsyncOperation(value), "ChainError");
});
```

## Complete Example: API Operations

```typescript
import PineApple from "@loremus299/pineapple";

type ApiError =
	| { kind: "ValidationError"; field: string }
	| { kind: "AuthError"; message: string }
	| { kind: "NetworkError"; code: string };

async function validateUserInput(data: any) {
	if (!data.email || !data.email.includes("@")) {
		throw new Error("Invalid email");
	}
	if (!data.password || data.password.length < 8) {
		throw new Error("Weak password");
	}
}

async function authenticateUser(email: string, password: string) {
	const response = await fetch("/api/auth", {
		method: "POST",
		body: JSON.stringify({ email, password }),
	});

	if (!response.ok) {
		throw new Error("Auth failed");
	}

	return response.json();
}

// Combine operations
async function login(email: string, password: string) {
	// Validate input
	const validation = PineApple.attempt(
		() => validateUserInput({ email, password }),
		"ValidationError",
	);

	// Authenticate
	const auth = PineApple.promise.attempt(
		() => authenticateUser(email, password),
		"AuthError",
	);

	// Handle errors
	return PineApple.promise.settle([validation, auth]).then((result) => {
		if (result.success) {
			return {
				success: true,
				user: result.data[1],
			};
		}

		// Handle specific error types
		return result.consume({
			ValidationError: (err) => ({
				success: false,
				error: { kind: "validation", field: err.field },
			}),
			AuthError: (err) => ({
				success: false,
				error: { kind: "auth", message: err.message },
			}),
			NetworkError: (err) => ({
				success: false,
				error: { kind: "network", code: err.code },
			}),
		});
	});
}
```

## Best Practices

1. **Always define error types with specific kinds** - Makes error handling explicit and type-safe

2. **Use attempt() for operations that can throw** - Automatically converts exceptions to PineApple errors. Use attempt for all external functions and wrappers around other libraries.

3. **Prefer sequential steps over long chains** - Create separate PineApple variables for each step. This makes:
   - **Debugging easier** - Each step is a separate variable you can inspect
   - **Logging clearer** - Log each step independently
   - **Error handling simpler** - Handle errors at each step individually

   ```typescript
   // GOOD: Sequential steps with logging
   const step1 = PineApple.attempt(step1Fn, "Step1");

   if (step1.success) {
   	console.log(`Step1 completed: ${step1.data}`);
   	const step2 = PineApple.attempt(step2Fn, "Step2");
   	if (step2.success) {
   		console.log(`Step2 completed: ${step2.data}`);
   		// continue...
   	} else {
   		console.error(`Step2 failed: ${JSON.stringify(step2.error)}`);
   	}
   } else {
   	console.error(`Step1 failed: ${JSON.stringify(step1.error)}`);
   }
   ```

4. **Use settle() for batch operations** - Combine multiple operations into one result

5. **Define specific error kinds** - Enables better error handling with consume()

6. **For async operations, use promise.\* methods** - Maintains the same patterns as sync methods

7. **Use consume() for multiple error types** - Centralizes error handling logic

8. **Always handle both success and error paths** - PineApple makes this explicit

9. **Log errors with full context** - Include step name, error kind, and any relevant data for better debugging:
   ```typescript
   if (errorResult.success) {
   	console.log(`Operation succeeded: ${JSON.stringify(errorResult.data)}`);
   } else {
   	console.error(`Operation failed:`, {
   		step: "MyOperation",
   		errorKind: errorResult.error.kind,
   		details: JSON.stringify(errorResult.error),
   		timestamp: new Date().toISOString(),
   	});
   }
   ```

## Common Patterns

### Pattern 1: Sequential Steps with Final Consumption (RECOMMENDED)

```typescript
import PineApple from "@loremus299/pineapple";

// Step 1: Parse incoming request / validate
const parse = PineApple.attempt(
  () => parseIncomingRequest(request),
  "ParseError"
);

// Step 2: Authorize user access
const auth = parse.chainOk(user => PineApple.attempt(
  () => authorizeUserAccess(user),
  "AuthError"
));

// Step 3: Resource authorization
const authorize = auth.chainOk(user => PineApple.attempt(
  () => checkResourcePermission(user, resource),
  "PermissionError"
));

// Step 4: Database query
const query = authorize.chainOk(user => PineApple.attempt(
  () => executeDatabaseQuery(user, resource),
  "QueryError"
));

// Final step: Consume all errors into user-friendly format
const userResult = query.consume<string>(
  ParseError: (err) => `Failed to parse request: ${err.kind}`,
  AuthError: (err) => `Authentication failed: ${err.kind}`,
  PermissionError: (err) => `Access denied: ${err.kind}`,
  QueryError: (err) => `Database error: ${err.kind}`
);

// Handle result
if (userResult.success) {
  return userResult.data;
} else {
  // Show toast message to user
  showUserToast(userResult.error);
  // Also log for debugging
  log.error({
    error: userResult.error,
    requestId: generateRequestId()
  });
}
```

### Pattern 2: Async Sequential Steps with Final Consumption

```typescript
import PineApple from "@loremus299/pineapple";

async function processUserRequest(request: Request) {
  // Step 1: Parse and validate
  const parse = await PineApple.promise.attempt(
    async () => {
      const body = await request.json();
      validateSchema(body);
      return body;
    },
    "ParseError"
  );

  // Step 2: Authorize user
  const auth = parse.chainOk(user => PineApple.promise.attempt(
    async () => {
      const token = await verifyToken(user.token);
      return checkUserAccess(token);
    },
    "AuthError"
  ));

  // Step 3: Check permissions
  const authorize = auth.chainOk(user => PineApple.promise.attempt(
    async () => {
      const perms = await checkPermissions(user, resource);
      return perms;
    },
    "PermissionError"
  ));

  // Step 4: Execute query
  const query = await authorize.chainOk(user => PineApple.promise.attempt(
    async () => {
      const result = await db.query(user, resource);
      return result;
    },
    "QueryError"
  ));

  // Consume into user-friendly string
  const errorMessage = query.consume<string>(
    ParseError: (e) => `Invalid request format`,
    AuthError: (e) => `Authentication failed`,
    PermissionError: (e) => `Access denied`,
    QueryError: (e) => `Database error`
  );

  if (query.success) {
    return query.data;
  } else {
    showUserToast(errorMessage);
    log.error({ error: query.error, requestId: generateRequestId() });
  }
}
```

### Pattern 2: Parallel Operations

```typescript
const pines = [
	PineApple.promise.attempt(op1, "Op1"),
	PineApple.promise.attempt(op2, "Op2"),
	PineApple.promise.attempt(op3, "Op3"),
];
const result = await PineApple.promise.settle(pines);
```

### Pattern 3: Error Transformation at Each Step

```typescript
import PineApple from "@loremus299/pineapple";

// Chain steps with error transformation
const result = PineApple.attempt(initialOperation, "InitOp")
	.chainError((err) =>
		PineApple.attempt(() => fallbackOperation(err), "Fallback"),
	)
	.chainOk((value) => PineApple.attempt(() => processValue(value), "Process"))
	.chainError((err) => PineApple.attempt(() => retryOperation(err), "Retry"));
```

### Pattern 4: Success Transformation Chain

```typescript
import PineApple from "@loremus299/pineapple";

// Chain success transformations
const result = PineApple.attempt(getInitialData, "GetData")
	.mapOk((data) => processData(data))
	.chainOk((processed) => saveResult(processed))
	.onOk((saved) => console.log("Saved successfully"));
```
