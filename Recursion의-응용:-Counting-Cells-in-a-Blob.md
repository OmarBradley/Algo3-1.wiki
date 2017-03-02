# 문제 설명
* 바이너리 이미지임
 * 각 이미지는 백그라운드 픽셀과, 이미지 픽셀로 나누어져 있음 
* 서로 연결된 image pixel들의 집합을 blob라고 한다
* 상하좌우 및 대각선도 연결된 것으로 간주함

# 그림
```kotlin
■□□□□□□■
□■■□□■□□
■■□□■□■□
□□□□□■□□
□■□■□■□□
□■□■□■□□
■□□□■□□■
□■■□□■■■
```

# 입출력
* 입력
    * N * N 의 2차원 그리드
    * 하나의 좌표(x, y)
* 출력
    * 픽셀 (x,y) 가 포함된 blob의 크기
    * 만약 (x,y) 가 어떤 blob에도 속하지 않으면 크기는 0임

# Recursive Thinking
    * 현재 픽셀이 속한 blob의 크기를 카운트 하려면
        * 만약 현재 픽셀이 Image Color가 아니라면 
            * return 0
        * 아니면 현재 픽셀이 Image Color라면
            * 현재 픽셀을 카운트 한다(count = 1)
            * 현재 픽셀을 중복 카운트 하는 것을 방지하기 위해 다른 색으로 칠한다
            * 현재 픽셀에 이웃한 모든 픽셀들에 대해서
                * 그 픽셀이 속한 blob의 크기를 카운트 하여 count에 더해준다
            * return count

# 코드 설명
```kotlin
   class CountingCell {
        // 텍스트 파일로 옮기기
        val maxRow = 8
        val rowX1: Array<Cell> = arrayOf(Cell.image, Cell.background, Cell.background, Cell.background, Cell.background, Cell.background, Cell.background, Cell.image) // 한 row의 칸들이 y축을 의미함
        val rowX2: Array<Cell> = arrayOf(Cell.background, Cell.image, Cell.image, Cell.background, Cell.background, Cell.image, Cell.background, Cell.background)
        val rowX3: Array<Cell> = arrayOf(Cell.image, Cell.image, Cell.background, Cell.background, Cell.image, Cell.background, Cell.image, Cell.background)
        val rowX4: Array<Cell> = arrayOf(Cell.background, Cell.background, Cell.background, Cell.background, Cell.image, Cell.background, Cell.background, Cell.background)
        val rowX5: Array<Cell> = arrayOf(Cell.background, Cell.image, Cell.background, Cell.image, Cell.background, Cell.image, Cell.background, Cell.background)
        val rowX6: Array<Cell> = arrayOf(Cell.background, Cell.image, Cell.background, Cell.image, Cell.background, Cell.image, Cell.background, Cell.background)
        val rowX7: Array<Cell> = arrayOf(Cell.image, Cell.background, Cell.background, Cell.background, Cell.image, Cell.background, Cell.background, Cell.image)
        val rowX8: Array<Cell> = arrayOf(Cell.background, Cell.image, Cell.image, Cell.background, Cell.background, Cell.image, Cell.image, Cell.image)
        val grid: Array<Array<Cell>> = arrayOf(rowX1, rowX2, rowX3, rowX4, rowX5, rowX6, rowX7, rowX8) // 여기가 x축을 의미

        fun countCells(x: Int, y: Int): Int {
            if (x < 0 || y < 0 || x >= maxRow || y >= maxRow) // x,y가 범위를 벗어났다면
                return 0
            else if (grid[x][y] != Cell.image) // 여기서 Cell.already_counted가 되었다면, 그 칸은 순환 호출이 끝남
                return 0
            else {
                grid[x][y] = Cell.already_counted
                return 1 + countCells(x - 1, y + 1) + countCells(x, y + 1) + countCells(x + 1, y + 1) + countCells(x - 1, y) + countCells(x + 1, y) + countCells(x - 1, y - 1) + countCells(x, y - 1) + countCells(x + 1, y - 1)
            }
        }
    }

    enum class Cell {
        background, image, already_counted
    }
```

# 예제
* 만약 4,2를 찍었다면? 13이 나와야함
```kotlin

■□□□□□□■
□■■□□◉□□
■■□□◉□◉□
□□□□□◉□□
□■□◉□◉□□
□■□◉□◉□□
■□□□◉□□◉
□■■□□◉◉◉

◉ 의 갯수를 살펴보면? 13개이다
```

# 시간 복잡도
* 한번 시간 복잡도를 계산해보자
 * 1칸에서 순환 호출이 일어나는 횟수는 8번이다
 * BaseCase는 상수시간임
 * 이 호출이 연결되어 있는 이미지 칸 마다 계속 호출된다
 * 문제) 이 문제에 최악의 시간 복잡도는?

