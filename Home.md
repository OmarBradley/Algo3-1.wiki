``# chapter 3 - 정렬 : 기본적인 정렬 알고리즘
## 정렬 알고리즘의 종류
* 간단하나 속도가 느린 정렬 <--- 오늘은 이를 알아본다
 * 버블정렬
 * 삽입정렬
 * 선택정렬
* 빠른 정렬
 * 합병정렬
 * 퀵정렬
 * 힙정렬
* O(n) 정렬
 * 기수정렬

## 삽입정렬
* 삽입정렬의 핵심
> 남아있는 **큰 값을** 남아있는 배열 중 **마지막 인덱스**에 삽입한다
* 삽입정렬의 소스코드
```kotlin
     fun selectionSort(array: Array<Int>) : Array<Int>{
        for (i in array.size-1 downTo 1) {
            var max = i
            for (j in 0..i) {
                if (array[max] < array[j]) {
                    min = j
                }
            }
            swap(max, i, array)
        }
        return array
    }

    fun swap(aIndex: Int, bIndex: Int, array: Array<Int>) {
        var temp = array[aIndex]
        array[aIndex] = array[bIndex]
        array[bIndex] = temp
    }
```
* 삽입정렬의 의사코드
```kotlin
 for(i in last downTo 1){ --> n-1 번 반복한다
   - A[0 ~ last] 중 가장 큰 수를 찾는다 --> O(n-1 + n-2 ~ + 1) -> O(n^2)
   - 가장 큰 수 A[max]와 A[i] 를 swap 한다 --> 상수시간
 }
```
* 삽입정렬의 시간 복잡도
> O(n^2)

## 선택정렬
* 선택정렬의 핵심
> **서로서로 비교**하여 큰 값을 뒤에 넣는다
* 선택정렬의 소스코드
```kotlin
   fun bobbleSort(array: Array<Int>): Array<Int> {
        for (i in array.size - 1 downTo 1) {
            var max = i
            for (j in 0..i) {
                if (array[max] < array[j]) {
                    swap(max, j, array)
                }
            }
        }
        return array
    }
```
* 선택정렬의 의사코드
```kotlin
 for(i in last downTo 1){ --> n-1 번 반복한다
   - if (A[i] > A[i+1]) --> O(n-1 + n-2 ~ + 1) -> O(n^2)
        가장 큰 수 A[max]와 A[i] 를 swap 한다 --> 상수시간
 }
```
* 선택정렬의 시간 복잡도
> O(n^2)

## 삽입정렬
* 삽입정렬의 핵심
> 앞에 **정렬되어있는 데이터**에 한 **숫자를 적당히 삽입**한다
* 삽입정렬의 소스코드
```kotlin
   fun insertionSort(array: Array<Int>): Array<Int> {
        for (i in 1..array.size - 1) {
            var value = array[i]
            var j = i - 1 // 문제1) 왜 앞에서부터 안하고 뒤에서부터 계산했을까?
            while (j >= 0 && array[j] > value) {
                array[j + 1] = array[j] // 문제2) 만약 자료형이 array가 아니라 LinkedList였으면 어떤 효과와 부작용을 가져 오는가?
                j--
            }
            array[j+1] = value
        }
        return array
    }
```
* 삽입정렬의 의사코드
```kotlin
 for(i in 1 downTo last){ --> n-1 번 반복한다
   A[1..i] 의 적당한 자리 중에 A[i]를 삽입한다
 }
```
* 삽입정렬의 시간 복잡도
 * 최악 : O(n^2)
  * 문제3) 최악의 경우는 무엇이 있을까요?
 * 최선 : O(n)
  * 문제4) 최선의 경우는 무엇이 있을까요?
 * 대략적으로 선택정렬과 버블정렬에 중간정도 한다



