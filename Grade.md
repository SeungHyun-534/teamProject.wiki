# Grade

<details>
<summary>코드</summary>

```c
void setGrade(int gradeCut[],Stu* arr[],int index){
    int total = arr[index]->midterm + arr[index]->final + arr[index]->hw;
    if(total >= gradeCut[0]) arr[index]->grade = 'A';
    else if(total >= gradeCut[1]) arr[index]->grade = 'B';
    else if(total >= gradeCut[2]) arr[index]->grade = 'C';
    else if(total >= gradeCut[3]) arr[index]->grade = 'D';
    else arr[index]->grade = 'F';
}

void setGradeCutline(int gradeCut[]){
    for(int i=0;i<4;i++){
        printf("몇점까지 %c로 하시겠습니까?\n",'A'+i);
        scanf("%d",&gradeCut[i]);
    }
    printf("커트라인이 재설정되었습니다.\n");
}
```
</details>

setGrade함수는 학생의 기록을 바탕으로 Grade를 산출해주는 기능이다.    
이때 Grade를 결정하는 기준은 gradeCut[]이라는 배열의 첫번째 인덱스의 값보다 크거나 같으면 A, 두번째 인덱스의 값보다 크거나 같으면 B, 세번째 인덱스의 값보다 크거나 같으면 C, 네번째 인덱스의 값보다 크거나 같으면 D, 그 이외의 경우는 F로 결정하게 된다.

gradeCut[] 배열 안의 값을 변경하기 위해서는 setGradeCutline함수를 사용하면 된다.   
setGradeCutline를 통해서 커트라인을 재조정할 수 있다. 실행결과는 다음과 같다.   
![setGradeCutline](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/setGradeCutline.PNG?raw=true)