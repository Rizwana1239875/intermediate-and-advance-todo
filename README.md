# Advance Todo App

An advanced Todo application with features like due dates, priorities, tags, search, and filtering capabilities.

## Features

- **Basic Todo Operations**: Add, edit, delete, and mark tasks as complete
- **Due Dates**: Assign due dates to tasks with relative date display (Today, Tomorrow, etc.)
- **Priorities**: Set task priorities (High, Medium, Low) with visual indicators
- **Tags**: Organize tasks with customizable tags
- **Search**: Real-time search through task titles and descriptions
- **Filtering**: Filter tasks by status, priority, and tags
- **Sorting**: Sort tasks by due date, priority, alphabetical, or creation date
- **Persistence**: All data saved locally in browser storage

## Tech Stack

- React 19
- TypeScript
- Zustand (state management)
- Tailwind CSS (styling)
- shadcn/ui (UI components)
- date-fns (date formatting)

## Project Structure

```
src/
├── components/     # React components
│   ├── ui/         # Reusable UI components (shadcn/ui)
│   ├── DatePicker.tsx
│   ├── TaskForm.tsx
│   ├── TaskItem.tsx
│   ├── TodoList.tsx
│   └── FilterControls.tsx
├── stores/         # State management
│   └── todoStore.ts
├── types/          # Type definitions
│   └── index.ts
├── utils/          # Utility functions
│   ├── dateUtils.ts
│   └── filterUtils.ts
└── lib/            # Utility libraries
    ├── utils.ts
    └── debounce.ts
```

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

## Development

This project follows a specification-driven development approach with detailed plans and tasks defined in the `specs/` directory.

## Contributing

See the specifications in `specs/` directory for planned features and implementation details."# intermediate-and-advance-todo" 
