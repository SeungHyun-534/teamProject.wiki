# CRUD
학생들의 성적을 입력 받고 관리할 수 있도록 만든 함수이다.


- Create 
<details> 
<summary>코드</summary>

```c
int Create(int gradeCut[],Stu* arr[],int index){   
    arr[index] = (Stu*)malloc(sizeof(Stu));

    printf("학생의 이름을 입력해주세요 :");
    scanf("%s",arr[index]->name);
    printf("학생의 학번을 입력해주세요 :");
    scanf("%d",&arr[index]->id);
    printf("중간고사 성적 : ");
    scanf("%f",&arr[index]->midterm);
    printf("기말고사 성적 : ");
    scanf("%f",&arr[index]->final);
    printf("과제점수 : ");
    scanf("%f",&arr[index]->hw);
    setGrade(gradeCut,arr,index);

    return 1;
}

```
</details>

학생의 이름, 학번, 중간고사 성적, 기말고사 성적, 과제점수를 입력받아 구조체에 저장할 수 있도록 만들었다. 실행 결과는 다음과 같다.   
![Create](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/create.PNG?raw=true)
