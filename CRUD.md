# CRUD
학생들의 성적을 입력 받고 관리할 수 있도록 만든 함수이다.
   
[Create](https://github.com/SeungHyun-534/teamProject/wiki/CRUD/_edit#create)   
[Read](https://github.com/SeungHyun-534/teamProject/wiki/CRUD/_edit#read)   
[Update](https://github.com/SeungHyun-534/teamProject/wiki/CRUD/_edit#update)   
[Delete](https://github.com/SeungHyun-534/teamProject/wiki/CRUD/_edit#delete)   

## Create 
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

학생의 이름, 학번, 중간고사 성적, 기말고사 성적, 과제점수를 입력받아 구조체에 저장할 수 있도록 만들었다. 함수를 실행하게 될 때 저장공간을 동적으로 할당하도록 하였다. 실행 결과는 다음과 같다.   
![Create](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/create.PNG?raw=true)
## Read
<details>
<summary>코드</summary>

```c
void Read(Stu* arr[],int index){ 
    printf("N0. 이름   학번      중간고사 기말고사 과제 성적\n");
    printf("===============================================\n");
    for(int i=0;i<index;i++){
        if(arr[i] == NULL) continue;
        printf("%2d. %3s %8d  %4.1f     %4.1f     %4.1f   %c\n",i+1,arr[i]->name,arr[i]->id,arr[i]->midterm,arr[i]->
        final,arr[i]->hw,arr[i]->grade);
    }
}
```
</details>

현재까지 저장된 학생들의 기록을 볼 수 있도록 만들었다. 실행 결과는 다음과 같다.   
![Read](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/read.PNG?raw=true)

## Update

<details>
<summary>코드</summary>

```c
void Update(int gradeCut[],Stu* arr[]){
    int index;
    printf("수정을 원하는 번호를 입력해주세요 :");
    scanf("%d",&index);
    --index;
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
    printf("==>수정되었습니다.\n");
}
```
</details>

기존에 존재하는 기록을 수정할 수 있는 함수이다. 만약 2번째 기록을 바꾸고 싶다면 2를 입력 후 학생의 기록을 다시 기입할 수 있다. 실행 결과는 다음과 같다.   
![Update](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/update.PNG?raw=true)

## Delete

<details>
<summary>코드</summary>

```c
int Delete(Stu* arr[],int index){
    int check;
    printf("정말로 삭제하시겠습니까?(예 : 1, 아니오 : 2)");
    scanf("%d",&check);

    if(check == 1){
        free(arr[index]); 
        arr[index] = NULL;
        printf("==> 삭제되었습니다.\n");
        return 1;
    }
    else if(check == 2){
        printf("취소되었습니다.\n");
    }

    return 0; 
    
}
```
</details>

원하는 기록을 삭제할 수 있다. 동적할당을 통해서 Create했으므로 메모리 할당을 해제하는 것으로 삭제로 대체했다. 그러므로 해당 배열에 NULL값이 존재하면 삭제된 기록이다. 실행 결과는 다음과 같다.   
![Delete](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/delete.PNG?raw=true)