# Graph

<details>
<summary>코드</summary>

```c
void Graph(Stu* arr[], int count){
    char gradeName[5] = {'A','B','C','D','F'};
    int check = 0;
    printf("\n---성적 전체 현황(막대그래프)---\n");
    for(int i=0; i<5; i++){
        for(int j=0; j<count; j++){
            if(gradeName[i] == arr[j]->grade){
                printf("=");
                check++;
            }
        }
        if(check > 0)
            printf("  %d %c\n",check, gradeName[i]);
        check = 0;
    }
}
```
</details>

Graph함수는 현재까지 입력된 학생들의 grade정보를 한눈에 볼 수 있게 그래프의 형태로 출력할 수 있는 기능이다.   
만약 A등급이 3명, B등급이 5명, C등급이 2명이면 다음과 같이 출력이 될 것이다.
   
=== 3 A   
===== 5 B   
== 2 C
   
실행결과는 다음과 같다. 다음사진은 A등급이 3명인 경우이다.
   
![Graph](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/graph.PNG?raw=true)