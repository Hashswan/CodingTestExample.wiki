
# 페이지 작성 연습하기.

1. 소스코드 출력 해보기

```
import java.util.Arrays;
import java.util.Scanner;

public class Alarm {
	public static void main(String[] args) {
		//N개의 정수가 주어졌을 떄, 최솟값과 최댓값을 구하는 프로그램
		Scanner sc = new Scanner(System.in);
		int N = sc.nextInt();
		int[] arr = new int[N];
		
		for(int i = 0; i<N; i++) {
			arr[i] = sc.nextInt();
		}
		sc.close();
		Arrays.sort(arr);
		System.out.print(arr[0] + " " + arr[N-1]);
		
	}
}


```
