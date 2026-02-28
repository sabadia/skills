# Building Forms with shadcn/ui

shadcn/ui forms are built using `react-hook-form` and `zod`. This is the required pattern for handling form validation and state.

## Required Components
First, ensure the core form components are installed. Use your MCP tools (`shadcn_get_add_command_for_items` with `@shadcn/form` and `@shadcn/input` or execute the standard CLI command):
```bash
npx shadcn@latest add form input
```

## Form Implementation Pattern
When building forms, **always** refer to the examples in the registry using the `shadcn_get_item_examples_from_registries` tool (e.g., query `form-demo`).

The general structure must follow these steps:
1. Define a Zod schema (`formSchema`).
2. Initialize `useForm` with the `zodResolver` and default values.
3. Wrap the native HTML `<form>` in the shadcn `<Form>` provider context.
4. Render each input within a `<FormField>` wrapper, utilizing the render prop to yield `<FormItem>`, `<FormLabel>`, `<FormControl>`, `<FormDescription>`, and `<FormMessage>`.

### Example

```tsx
"use client"

import { zodResolver } from "@hookform/resolvers/zod"
import { useForm } from "react-hook-form"
import { z } from "zod"

import { Button } from "@/components/ui/button"
import {
  Form,
  FormControl,
  FormDescription,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form"
import { Input } from "@/components/ui/input"

const formSchema = z.object({
  username: z.string().min(2, {
    message: "Username must be at least 2 characters.",
  }),
})

export function ProfileForm() {
  const form = useForm<z.infer<typeof formSchema>>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      username: "",
    },
  })

  function onSubmit(values: z.infer<typeof formSchema>) {
    console.log(values)
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-8">
        <FormField
          control={form.control}
          name="username"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Username</FormLabel>
              <FormControl>
                <Input placeholder="shadcn" {...field} />
              </FormControl>
              <FormDescription>
                This is your public display name.
              </FormDescription>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit">Submit</Button>
      </form>
    </Form>
  )
}
```

This pattern ensures accessibility, seamless error handling, and correct integration with Radix UI primitives.
