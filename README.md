# CodeFlixLabs — C++ Fundamentals + DSA Practice Archive

This repository is a personal practice archive of C++ exercises completed as part of the **C++ Fundamentals + DSA (Complete Course)** on CodeFlixLabs.

## What's Inside

Each exercise lives in its own folder under the top-level course directory. Every folder contains a single `solution.cpp` file with the completed solution for that exercise.

## Folder Naming Convention

Exercise folder names include a **platform-generated unique ID** appended after a hyphen (e.g., `Sum of Two Numbers-686ba451afb24279bb9d97fe`). These IDs are intentionally preserved to maintain a one-to-one mapping with the original course platform. Do not rename or reorganize these folders.

## Repository Structure

```
CodeFlixLabs/
├── README.md                          ← you are here
├── .gitignore
└── C++ Fundamentals + DSA (Complete Course)-685712974f0367fc4d6a02d5/
    ├── Sum of Two Numbers-686ba451afb24279bb9d97fe/
    │   └── solution.cpp
    ├── Binary Search in a Sorted Array-6864d8bec1fd9b76d4092056/
    │   └── solution.cpp
    └── ... (many more exercise folders)
```

## Usage

- **Browse exercises**: Navigate into any exercise folder and open `solution.cpp` to read the solution.
- **Compile locally**: Each solution is a standalone C++ program. You can compile and run it with:
  ```bash
  g++ -o solution solution.cpp
  ./solution
  ```
- **Build artifacts**: Compiled binaries and object files are excluded via `.gitignore`.

## Notes

- This is an educational/practice repository. Solutions reflect individual practice and may not represent optimal approaches.
- The course structure and exercise ordering are preserved as they appeared on the original platform.
