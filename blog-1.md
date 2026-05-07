Blog 1: Why Not is Dangerous and Why Unknown is Better

TypeScript’s type safety helps prevent runtime errors. But the any type removes this safety.

Why there is any is a problem

The `any` type turns off type checking, so TypeScript can't catch errors.

let data: any = "Hello";
data.toFixed(); 

For example here string is treated as number method which causes runtime errors.

Unknown is safer why

Type checking is necessary before using the unknown type.

let data: unknown = "Hello"

if(typeof data === "string")
{ 
console.log(data.toUpperCase());
}
Sharpening the Type

Narrowing a type means making a general type more specific, using checks like instanceof or typeof.

function printValue(value: unknown)
{
if (typeof value === "number") 
{ 
console.log(value.toFixed(2)); 
} 
}

Conclusion
any removes type safety and increases risk
unknown is safer because it requires type checking
Type narrowing ensures safe usage of unknown values
