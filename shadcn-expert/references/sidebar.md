# Implementing Sidebar in shadcn/ui

The Sidebar component is one of the most complex in the shadcn/ui ecosystem. It uses a compound component pattern and relies on a context provider for state management (collapsed/expanded, mobile views).

## 1. Installation
Always use the CLI to install the sidebar and its dependencies:
```bash
npx shadcn@latest add sidebar
```

## 2. Core Structure
A standard sidebar implementation requires wrapping your layout (or a portion of it) in a `SidebarProvider`.

### Basic Layout Example
```tsx
import { SidebarProvider, SidebarTrigger } from "@/components/ui/sidebar"
import { AppSidebar } from "@/components/app-sidebar"

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <SidebarProvider>
      <AppSidebar />
      <main>
        <SidebarTrigger />
        {children}
      </main>
    </SidebarProvider>
  )
}
```

## 3. The `AppSidebar` Component
The `AppSidebar` (usually in `components/app-sidebar.tsx`) is where you define the content. Use the provided primitives:

```tsx
import {
  Sidebar,
  SidebarContent,
  SidebarFooter,
  SidebarHeader,
  SidebarGroup,
  SidebarGroupLabel,
  SidebarGroupContent,
  SidebarMenu,
  SidebarMenuItem,
  SidebarMenuButton,
} from "@/components/ui/sidebar"
import { Home, Settings, User } from "lucide-react"

export function AppSidebar() {
  return (
    <Sidebar>
      <SidebarHeader>
        <h2 className="px-4 text-lg font-semibold">My App</h2>
      </SidebarHeader>
      <SidebarContent>
        <SidebarGroup>
          <SidebarGroupLabel>Application</SidebarGroupLabel>
          <SidebarGroupContent>
            <SidebarMenu>
              <SidebarMenuItem>
                <SidebarMenuButton asChild>
                  <a href="/">
                    <Home />
                    <span>Home</span>
                  </a>
                </SidebarMenuButton>
              </SidebarMenuItem>
              {/* Add more items here */}
            </SidebarMenu>
          </SidebarGroupContent>
        </SidebarGroup>
      </SidebarContent>
      <SidebarFooter>
        <SidebarMenu>
          <SidebarMenuItem>
            <SidebarMenuButton asChild>
              <a href="/profile">
                <User />
                <span>Profile</span>
              </a>
            </SidebarMenuButton>
          </SidebarMenuItem>
        </SidebarMenu>
      </SidebarFooter>
    </Sidebar>
  )
}
```

## 4. Key Considerations
- **Collapsible State**: The sidebar state (collapsed/expanded) is managed automatically by `SidebarProvider`. You can use `useSidebar()` hook to access `open`, `setOpen`, and `isMobile`.
- **Responsive Design**: The sidebar automatically switches to a drawer/sheet on mobile.
- **Customization**: Since the code is in your project, you can easily modify the transition speeds, widths, or styles in `components/ui/sidebar.tsx`.
- **Lucide Icons**: Always use `lucide-react` icons within `SidebarMenuButton`.
