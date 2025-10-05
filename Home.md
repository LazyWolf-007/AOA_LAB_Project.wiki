Welcome to the AOA_LAB_Project wiki!

       ##  Delivery Route Optimizer - COMPLETED

A hybrid delivery route optimization system has been successfully built combining C algorithms with a Python Flask web application. The system compares three algorithms - Dynamic Programming, Branch & Bound, and Greedy - for assigning delivery routes to multiple drivers.

         What Was Built

     algorithms.h: Header file with function signatures and data structures
     greedy.c: Nearest neighbor greedy algorithm implementation
     dp.c: Dynamic programming balanced partition approach
     branch_bound.c: Branch & bound with state-space search and pruning
     utils.c: Shared utility functions to avoid duplication
     Makefile: Build script for shared library compilation
     test.c: Comprehensive test program for C algorithms

         Python Flask Backend ✅
   app.py: Main Flask application with REST API endpoints
   database.py: SQLite database helper with CRUD operations
   algorithm_wrapper.py: ctypes wrapper for C-Python integration
- **config.py**: Configuration settings and validation
       
        Web Frontend ✅
   index.html: Modern, responsive single-page application
   style.css: Clean, card-based design with algorithm-specific styling
   script.js: Interactive JavaScript with API integration


Project Structure ✅
```
delivery_route_optimizer/
├── c_algorithms/
│   ├── algorithms.h          # Header declarations
│   ├── utils.c              # Shared utility functions
│   ├── greedy.c             # Greedy algorithm
│   ├── dp.c                 # Dynamic Programming
│   ├── branch_bound.c       # Branch & Bound
│   ├── test.c               # Test program
│   ├── Makefile             # Build script
│   └── algorithms.dll       # Compiled shared library
├── backend/
│   ├── app.py               # Flask application
│   ├── database.py          # SQLite helper
│   ├── algorithm_wrapper.py  # ctypes wrapper
│   └── config.py            # Configuration
├── templates/
│   └── index.html           # Main UI
├── static/
│   ├── css/style.css       # Styling
│   └── js/script.js        # Frontend logic
├── data/                   # Database directory
├── requirements.txt        # Python dependencies
├── run.bat                # Windows setup script
├── run.sh                 # Linux/macOS setup script
└── README.md              # Documentation
```