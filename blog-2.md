How do Pick and Omit utility types prevent code duplication while creating specialized "slices" of a master interface? Discuss how this keeps your code DRY (Don't Repeat Yourself).

Introduction: Have you ever found yourself in a situation where you have a large interface, but you only need a few specific fields for a certain function or component? Many developers solve this by copy-pasting those fields into a brand-new interface.

This practice leads to a major problem: Code Duplication. If you update the master interface, you must manually sync all the copied versions, which increases the chance of bugs and makes maintenance a nightmare. The solution lies in two powerful TypeScript Utility Types: Pick and Omit. These tools allow you to create specialized "slices" of an interface while keeping your code DRY Don't Repeat Yourself.

1.The Problem: DRY Violation Imagine you have a comprehensive User interface that tracks everything from sensitive passwords to metadata:
interface User {
id: number;
name: string;
email: string;
password: string;
age: number;
isAdmin: boolean;
createdAt: Date;
}
Creating separate interfaces for a "Registration Form" or a "Public Profile" by hand-coding them is inefficient. If the type of name changes from string to an object, you would have to update it in multiple places.

2.Pick Select Exactly What You Need
Pick <Type, Keys> creates a new type by selecting a set of properties from an existing one. It is best used when you only need a small handful of fields from a large object.
How it works:
Good: Pick only the fields needed for registration
type RegistrationData = Pick<User, "name" | "email" | "password">;
Resulting Type:
{
name: string;
email: string;
password: string;
}
By using Pick, if you update the User interface, RegistrationData stays automatically synchronized.

3.Omit Remove What You Don't Need
Omit<Type, Keys> is the opposite of Pick. It creates a new type by picking all properties from an interface and then removing specific keys. This is ideal when you want almost everything from an interface except for a few sensitive or irrelevant fields.
How it works:
Good: Remove sensitive fields for a public-facing profile
type PublicProfile = Omit<User, "password" | "isAdmin">;
Resulting Type:
{
id: number;
name: string;
email: string;
age: number;
createdAt: Date;
}

4.Keeping Code DRY and Maintainable: Using these utilities ensures a Single Source of Truth. Instead of having five different definitions for a "User," you have one master interface and several dynamic "slices"
Automatic Sync: Change a type in the master interface, and every Pick and Omit updates instantly.
Security: Easily exclude sensitive data like password or salt before sending objects to the frontend.
Readability: It makes it clear to other developers exactly which subset of data a function or component requires.

Conclusion: Pick and Omit are small but mighty tools in the TypeScript ecosystem. They prevent the headache of manual updates and keep your codebase clean.

The Simple Rule: Use Pick when you need just a few specific fields.
Use Omit when you want everything except a few fields.
Stop copy-pasting and start deriving. Your future self will thank you for the maintainable, DRY code!
