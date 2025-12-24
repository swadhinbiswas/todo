# Advanced Todo Application

A comprehensive multi-module todo application demonstrating Roast's capabilities.

## Project Structure

```
advanced_todo/
├── roast.toml                # Project configuration
├── README.md                 # This file
├── src/
│   ├── main.roast            # Entry point
│   ├── models/               # Data models
│   │   ├── todo.roast        # Todo and Priority classes
│   │   ├── category.roast    # Category class
│   │   └── user.roast        # User settings and stats
│   ├── storage/              # Data persistence
│   │   ├── file_db.roast     # File-based database
│   │   └── cache.roast       # In-memory cache
│   ├── services/             # Business logic
│   │   ├── todo_service.roast    # Todo operations
│   │   └── stats_service.roast   # Statistics & analytics
│   ├── ui/                   # User interface
│   │   └── console.roast     # Terminal UI
│   └── utils/                # Utilities
│       └── helpers.roast     # Helper functions
└── tests/
    └── test_todo.roast       # Unit tests
```

## Features

- ✅ Create, read, update, delete todos
- 🏷️ Tag management
- 📁 Category organization
- ⭐ Priority levels (Low, Medium, High, Critical)
- 📊 Productivity statistics and reports
- 🔍 Search functionality
- 💾 File-based persistence
- 🧪 Unit tests

## Quick Start

### Using Kitchen (Package Manager)

```bash
# Create virtual environment and install dependencies
cd examples/advanced_todo
kitchen venv
kitchen install

# Run the application
kitchen run

# Run tests
kitchen test
```

### Using roastc directly

```bash
cd examples/advanced_todo
roastc run src/main.roast
```

## Architecture

### Layers

1. **Models** - Data structures (Todo, Category, User, Priority)
2. **Storage** - Data persistence (FileDatabase, TodoCache)
3. **Services** - Business logic (TodoService, StatisticsService)
4. **UI** - User interface (ConsoleUI)
5. **Utils** - Helper functions

### Key Classes

- `Todo` - Main todo item with title, description, tags, priority
- `Category` - Organization categories with icons and colors
- `TodoService` - Orchestrates CRUD operations
- `StatisticsService` - Analytics and productivity tracking
- `ConsoleUI` - Interactive terminal interface

## Usage

```
┌─────────────────────────────────────────────────┐
│                   MAIN MENU                     │
├─────────────────────────────────────────────────┤
│  1. 📋 List all todos                           │
│  2. ➕ Add new todo                             │
│  3. ✅ Mark todo done                           │
│  4. 🔄 Toggle todo status                       │
│  5. 🗑️  Delete todo                              │
│  6. 🏷️  Manage tags                              │
│  7. 📁 Filter by category                       │
│  8. 🔍 Search todos                             │
│  9. 📊 Show statistics                          │
│  0. 💾 Save and exit                            │
└─────────────────────────────────────────────────┘
```

## Data Storage

Todos are stored in `/tmp/advanced_todo/todos.txt` in pipe-delimited format:
```
id|title|description|done|priority|category_id|tags
```

## License

MIT
