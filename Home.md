# Overview
This document outlines the approach for solving the problem of optimally placing five rectangles within a 100x100 unit space. The objective is to minimize the total area used while adhering to specific placement rules and constraints.
# Problem Statement
You are tasked with placing five rectangles of random dimensions within a 100x100 unit space. The solution should ensure the rectangles are placed optimally to minimize the area used. The placement must follow these rules:

1. Non-Overlapping: Rectangles must not overlap with each other.
2. Separation: Maintain a separation of one unit between adjacent rectangles.
3. Rotation: Rectangles can be rotated by 90 degrees.
4. No Pre-Sorting: Rectangles should not be sorted before placement.
5. Error Handling: If placement is not possible due to space constraints, the solution must generate an appropriate error message.
6. Visualization: The results should include a plot showing the placement of rectangles, including their dimensions, rotation (if any), and positions.
# Algorithm
## Recursive Partitioning (Divide and Conquer)
The problem is approached using a Recursive Partitioning algorithm. The steps involved are:

1. Initial Setup: Begin with a 100x100 unit space.
2. Recursive Division: Divide the available space into smaller regions recursively. Each subregion is further divided until an appropriate placement for each rectangle is found.
3. Placement Check: Attempt to place each rectangle within the current subregion. If a rectangle does not fit, rotate it and try again.
4. Error Handling: If no valid placement is found for a rectangle, the algorithm raises an error indicating that placement is not possible.
5. Optimal Placement: Continue the recursive process until all rectangles are placed while ensuring the area used is minimized and constraints are respected.
# Implementation Details
## 1. Rectangle Class
* Attributes: Width, height, and rotation status.
* Methods: Rotate the rectangle by swapping width and height.
## 2. Placement Function
* Functionality: Recursively attempt to place rectangles in the available space. Handles rotation and ensures that rectangles fit within the subregions.
## 3. Visualization
* Plotting: Use matplotlib to visualize the placement of rectangles. The plot will show:
* Rectangle dimensions
* Position in the 100x100 space
* Rotation status if applicable
## 4. Error Handling
* Placement Error: If placement is not feasible due to constraints, the algorithm raises a ValueError with an appropriate error message.
# Running the Code
1. Prerequisites: Ensure Python and the matplotlib library are installed.
2. Execution: Run the provided Python script to perform rectangle placement and generate the plot.
3. Results: View the generated plot to verify the placement of rectangles
# Example Output
The example output includes a plot that demonstrates the placement of the five rectangles within the 100x100 unit space. The plot will visually represent the rectangles' dimensions, positions, and rotations.
# Conclusion
This wiki provides a detailed explanation of the approach to solving the optimal rectangle placement problem using Recursive Partitioning. The solution ensures that all constraints are met and includes a visual representation of the results.