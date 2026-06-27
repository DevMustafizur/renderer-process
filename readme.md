```text
Renderer Process
│
├── Main Thread
│   │
│   ├── JavaScript Runtime
│   │   ├── V8 Engine
│   │   ├── Call Stack
│   │   ├── Heap Memory
│   │   ├── Event Loop
│   │   ├── Task Queue (Macrotask Queue)
│   │   └── Microtask Queue
│   │
│   └── Blink Rendering Engine
│       ├── HTML Parser
│       ├── CSS Parser
│       ├── DOM
│       ├── CSSOM
│       ├── Render Tree
│       ├── Layout (Reflow)
│       ├── Paint
│       ├── Style Engine
│       ├── Window Object
│       └── Web APIs
│
├── Compositor Thread
│
├── Raster Threads
│
├── Worker Threads
│   ├── Web Worker
│   ├── Shared Worker
│   └── Service Worker
│
├── IPC (Inter-Process Communication)
│
└── GPU Communication
```