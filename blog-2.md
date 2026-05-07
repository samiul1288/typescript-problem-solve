enerics in TypeScript help us write reusable and type-safe code. They allow us to use the same function or structure with different data types without losing type safety.

Why Generics are useful

Without generics, we often use any, which removes type safety and can cause errors. Generics solve this problem by keeping the correct type.

Basic Generic Function
function identity<T>(value: T): T {
  return value;
}

This function works with any type while keeping the original type safe.

Example:

const num = identity<number>(10);
const str = identity<string>("Hello");
Generic with Array
function getFirst<T>(arr: T[]): T {
  return arr[0];
}

This works for any type of array.

Generic Interface
interface ApiResponse<T> {
  data: T;
  success: boolean;
}

Example:

const response: ApiResponse<{ name: string }> = {
  data: { name: "John" },
  success: true,
};

Conclusion
Generics make TypeScript code:
Reusable
Type-safe
Flexible
Easy to maintain
