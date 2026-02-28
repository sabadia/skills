# Custom Registries in shadcn/ui

Registries allow you to publish and distribute custom code, components, and hooks that can be installed via the shadcn CLI (`npx shadcn@latest add <url>`). 

When users ask to create a custom shadcn registry, you must follow the correct JSON schemas for index files and registry items.

## 1. Registry Index (`registry.json`)
The entry point for a registry is an index file (e.g., `index.json`) that defines the collection. It must follow the `registry.json` schema.

**Example `registry.json`**:
```json
{
  "$schema": "https://ui.shadcn.com/schema/registry.json",
  "name": "my-registry",
  "homepage": "https://my-domain.com",
  "items": [
    {
      "name": "my-custom-button",
      "type": "registry:component",
      "title": "My Custom Button",
      "description": "A highly customized button component.",
      "dependencies": ["framer-motion"],
      "registryDependencies": ["button"],
      "files": ["registry/components/my-custom-button.tsx"]
    }
  ]
}
```

## 2. Registry Items (`registry-item.json`)
Individual registry items can be defined directly in the main index file, or extracted into their own individual JSON files using the `registry-item.json` schema. This is useful for large registries.

**Example `registry-item.json`**:
```json
{
  "$schema": "https://ui.shadcn.com/schema/registry-item.json",
  "name": "hello-world",
  "type": "registry:component",
  "title": "Hello World",
  "description": "A simple hello world component.",
  "dependencies": ["lucide-react"],
  "registryDependencies": ["card"],
  "files": [
    {
      "path": "registry/components/hello-world.tsx",
      "content": "export default function HelloWorld() { return <div>Hello World</div> }",
      "type": "registry:component"
    }
  ]
}
```

## Workflows
When creating a registry for a user:
1. Ensure the component source files are properly configured (e.g., standardizing imports with `@/components/ui/...`).
2. Construct the item metadata (dependencies, internal shadcn component dependencies).
3. Validate that paths are accurate relative to the final deployment URL.
