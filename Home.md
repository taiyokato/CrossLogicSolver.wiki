# Welcome to the CrossLogicSolver wiki!

## [TAKE ME TO THE ALGORITHM NOW](https://github.com/taiyokato/CrossLogicSolver/wiki/Algorithm)

### Class, Struct, and Enum
#### Class
* Program
  * Required program entry point
* Solver
  * Main runner and algorithm container
* Reader
  * Reads the file and processes the inputs

#### Struct
* Point
  * The coordinate system usable in any grid program. X is vertical and Y is horizontal

#### Enum
* Axis
  * Horizontal or Vertical

### Method List
#### General methods
* Initialize()
* Solve()
* Populate<T>(T[], int, int, T)

#### Grid access
* GridSame(ref int[][], ref int[][])
* CopyGrid(int[][], ref int[][])
* GetVerticalGrid(int)
* IsInBound(Point)
* IsInBound(int)
* IsInBound(int, int)


#### Algorithm
* Advanced()
* AdvGetOverLappingArea3(int[], int[])
* MergeSame(int[][])
* SumInputs(int[])

#### CUI Print out
* CreateLabel(int[])
* Digits(int)
* GetMaxCharCount(Axis)
* PrintAll(bool, bool)
* PrintHorizontalBorder(bool, bool)
* PrintLabel(int, Axis)
* PrintVerticalLabel()
* VerticalLabelPrepare()

#### Debug use
* VisualCheck(int[][])