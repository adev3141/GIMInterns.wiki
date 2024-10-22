# 2024 2nd Batch of Interns GML <-> GIMData Roadmap

## Overview

Welcome to the 2024 internship program focused on bridging the GML and GIMData file formats. This roadmap outlines the phases, milestones, and key tasks that will guide you through the internship. By the end of this program, you will have developed a robust understanding of C#, GML, and GIMData, culminating in a fully functional program that converts GML files into GIMData and vice versa.

## Table of Contents

1. [Phase 1: Foundation](#phase-1-foundation)
   - Repository Setup
   - C# Basics
   - GML File Research
   - Reader/Writer Decision
   - Basic c# and REACTJS Program to Read/Write GML Files
2. [Phase 2: GIMData Exploration](#phase-2-gimdata-exploration)
   - Introduction to GIMData
   - 3D Data Storage in GIMData
   - GIMData Functionality
3. [Phase 3: GML to GIMData Conversion](#phase-3-gml-to-gimdata-conversion)
   - Merging Knowledge
   - Program Development
   - Final Testing and Documentation
4. [Best Practices and Resources](#best-practices-and-resources)
   - Coding Standards
   - Documentation Guidelines
   - Helpful Resources

## Phase 1: Foundation

### 1.1 GitHub Repository Setup

- **Milestone:** Complete the setup of the GitHub repository with well-defined branches.
- **Tasks:**
  - Create the repository with the appropriate naming convention.
  - Define branch structure: `main`, `develop`, and feature branches.
  - Set up branch protection rules.
  - Write an initial `README.md` outlining the project.

### 1.2 C# Basics (OOP & Data Structures)

- **Milestone:** Strengthen understanding of C# fundamentals.
- **Tasks:**
  - [Complete assignments focused on Object-Oriented Programming (OOP)].(https://docs.microsoft.com/en-us/dotnet/csharp/)

  - Study data structures in C# (e.g., lists, dictionaries, queues).
  - Practice file management in C#: reading/writing files, working with streams.

### 1.3 GML File Research

- **Milestone:** Gain a deep understanding of GML file structure and content.
- **Tasks:**
  - Document the GML file structure and its elements.
  - Find out if z-value is supported in GML files.
  - Analyze example GML files to identify common patterns.
  - Explore existing open-source GML readers and writers.

### 1.4 Reader/Writer Decision

- **Milestone:** Decide whether to use an existing open-source GML reader/writer or develop a custom one.
- **Tasks:**
  - Compare the capabilities of open-source solutions.
  - Assess the pros and cons of creating a custom reader/writer.
  - Make a decision and document the rationale.

### 1.5 Program to Read/Write GML Files

- **Milestone:** Develop a basic program to read and write GML files.
- **Tasks:**
  - Develop a react app that reads and displayed gml files.(https://github.com/adev3141/GIMInterns/wiki/React-GML-reader-page)
  - Develop a c# app that reads gml files
  - Validate the program against a variety of GML files.
  - Ensure the program adheres to clean code principles.

## Phase 2: GIMData Exploration

### 2.1 Introduction to GIMData

- **Milestone:** Understand the core concepts of GIMData.
- **Tasks:**
  - Study GIMData’s file structure and data types.
  - Document how GIMData represents 3D objects.
  - Explore the GIMData documentation and community resources.

### 2.2 3D Data Storage in GIMData

- **Milestone:** Learn how GIMData stores and processes 3D data.
- **Tasks:**
  - Analyze sample GIMData files to understand data storage.
  - Experiment with manipulating GIMData files in C#.
  - Identify key functions and classes in GIMData relevant to 3D data.

### 2.3 GIMData Functionality

- **Milestone:** Master the essential functions and capabilities of GIMData.
- **Tasks:**
  - Develop small programs that use GIMData’s functions.
  - Document insights and best practices for working with GIMData.
  - Share learnings with the team through wiki updates.

## Phase 3: GML to GIMData Conversion (Pair development)

### 3.1 Merging Knowledge

- **Milestone:** Integrate knowledge from Phases 1 and 2.
- **Tasks:**
  - Design the conversion workflow from GML to GIMData and vice versa.
  - If z-value is not supported in GML, convert 2D GML files to 3D GIMData using the right GIMData elements.
  - Identify challenges and potential issues early.
  - Collaborate with peers to refine the approach.
  - Once a correct GIMData is create from a GML file, test it out the correctness of the created GIMData by converting it to a GLB file using the existing converter in the GIMTransfer repo. Upload the glb file on the following viewer (https://gltf-viewer.donmccurdy.com).

### 3.1 Merging Knowledge

- **Milestone:** Integrate knowledge from Phases 1 and 2.
- **Tasks:**
  - Design the conversion workflow from GML to GIMData and vice versa.
  - If z-value is not supported in GML, convert 2D GML files to 3D GIMData using the right GIMData elements.
  - Identify challenges and potential issues early.
  - Collaborate with peers to refine the approach.
  - Once a correct GIMData is create from a GML file, test it out the correctness of the created GIMData by converting it to a GLB file using the existing converter in the GIMTransfer repo. Upload the glb file on the following viewer (https://gltf-viewer.donmccurdy.com).

### 3.2 BREP Format conversion

- **Milestone:** Convert GIMData to BREP based file formats.
- **Tasks:**
  - Implement the conversion logic in C# from GIMData to STEP and IFC.
  - Test the program with various GML files.
  - Iterate based on feedback and testing results.

### 3.3 Final Testing and Documentation

- **Milestone:** Finalize the program and prepare for deployment.
- **Tasks:**
  - Perform thorough testing and code reviews.
  - Document the program’s usage, limitations, and future improvements.
  - Create a user guide for the conversion program.

## Best Practices and Resources

### Coding Standards

- Follow C# coding conventions.
- Ensure code is modular, reusable, and well-documented.

### Documentation Guidelines

- Use markdown effectively for clarity and readability.
- Maintain consistent structure across wiki pages.
- Regularly update the wiki with new findings and progress.

### Helpful Resources

- [Microsoft C# Documentation](https://docs.microsoft.com/en-us/dotnet/csharp/)
- [GitHub Guides](https://guides.github.com/)
- [GML File Format Specification](#)
- [GIMData Official Documentation](#)
