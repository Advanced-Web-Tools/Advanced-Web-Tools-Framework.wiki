> **Applies to:** AWT Framework · Core Documentation · v1.0 **Target Audience:** Core Developers & Package Authors 
> **Last updated:** 2026

---

## 1. Overview

Welcome to the Advanced-Web-Tools (AWT) Framework technical wiki.

AWT is a robust, modular PHP framework built around SOLID design principles. It provides developers with a highly decoupled architecture, featuring a dynamic package execution lifecycle, a fluent database and schema management layer, a strictly typed object handling system, routers, controllers. middleware, Virtual File System, events, shared objects, built in admin support and many more.

This wiki serves as the central technical reference for understanding the framework's internal subsystems, their APIs, and their intended lifecycles.

---

## 2. Core Subsystems

The framework is divided into distinct, single-responsibility layers. Select a component below to read its full technical reference:

### Runtime & Architecture

- **Package Initialization and Execution System:** The core machinery that discovers, loads, and executes plugins, themes, and system components at startup via the `RuntimeAPI`.
    
- **:** A lightweight, decoupled publish-subscribe broker (`EventDispatcher`) for broadcasting named events to isolated listener objects.
    

### Data & Persistence Layer

- **:** The core PDO abstraction layer, featuring a fluent `QueryBuilder` and a read-through caching system with condition-aware invalidation.
    
- **[Schema Migration and Creation](Schema Migration and Creation.md):** A fluent, type-safe DDL API (`TableWizard` and `ColumnCreator`) for generating tables, columns, and indexes at runtime while keeping the framework's internal registry in sync.
    
- **[ORM (Model) Layer](ORM (Model) Layer.md):** The active record implementation (`Model` and `ModelCollection`) handling single-row lifecycle management and lightweight, eager-loaded relational mapping.
    

### Core Utilities

- **:** Database-backed configuration management that loads at boot, hydrating settings into memory and registering them globally via the `Config` facade.
    
- **[Dynamic Objects and Collections](Dynamic Objects and Collections.md):** Infrastructure for dynamic instantiation (`ObjectFactory`, `ObjectHandler`) and optionally strict-typed, sortable, and searchable memory containers (`ObjectCollection`).
    

---

## 3. Design Philosophy

If you are developing core components or authoring new packages for AWT, keep the following architectural principles in mind: