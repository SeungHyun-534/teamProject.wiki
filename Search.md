# Search

원하는 데이터를 검색하여 출력할 수 있는 기능이다. 총 4가지의 검색 방법이 존재하며 이름, 학번, 최종 성적, Grade를 이용할 수 있다.   
   
[searchName](https://github.com/SeungHyun-534/teamProject/wiki/Search#searchname)   
[searchId](https://github.com/SeungHyun-534/teamProject/wiki/Search#searchid)   
[searchTotal](https://github.com/SeungHyun-534/teamProject/wiki/Search#searchtotal)   
[searchGrade](https://github.com/SeungHyun-534/teamProject/wiki/Search#searchgrade)

## searchName

<details> 
<summary>코드</summary>

```c
void searchName(Stu* arr[],int count){
    char name [20];
    printf("검색할 이름을 입력해주세요 :");
    scanf("%s",name);
    printf("\n--------------검색 결과-------------\n");
    printf("N0. 이름   학번      중간고사 기말고사 과제 성적\n");
    printf("===============================================\n");
    for(int i=0;i<count;i++){
        if(arr[i] == NULL) continue;
        if(strstr(arr[i]->name,name))
            printf("%2d. %3s %8d  %4.1f     %4.1f     %4.1f   %c\n",i+1,arr[i]->name,arr[i]->id,arr[i]->midterm,arr[i]->
            final,arr[i]->hw,arr[i]->grade);
    }
}
```
</details>

구조체 name 멤버를 이용하는 검색 기능이다.   
문자열을 입력 받아 name 멤버의 문자열과 비교한다. 이때 입력 받은 문자열이 존재하면 해당하는 구조체의 데이터들을 출력을 하도록 만들었다. strstr함수를 이용하여 문자열이 존재하는지 확인했다. 실행 결과는 다음과 같다.
   
![](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/SearchName.PNG?raw=true)

## searchId

<details> 
<summary>코드</summary>

```c
void searchId(Stu* arr[],int count){
    int id;
    printf("검색할 학번을 입력해주세요 :");
    scanf("%d",&id);
    printf("\n--------------검색 결과-------------\n");
    printf("N0. 이름   학번      중간고사 기말고사 과제 성적\n");
    printf("===============================================\n");
    for(int i=0;i<count;i++){
        if(arr[i] == NULL) continue;
        if(arr[i]->id == id)
            printf("%2d. %3s %8d  %4.1f     %4.1f     %4.1f   %c\n",i+1,arr[i]->name,arr[i]->id,arr[i]->midterm,arr[i]->
            final,arr[i]->hw,arr[i]->grade);
    }
}
```
</details>

구조체 id 멤버를 이용한 검색 기능이다.   
숫자를 입력 받아 id 멤버의 값과 같다면 해당하는 구조체의 데이터들을 출력을 하게 된다. 실행 결과는 다음과 같다.
   
![](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/SearchId.PNG?raw=true)

## searchTotal

<details> 
<summary>코드</summary>

```c
void searchTotal(Stu* arr[],int count){
    float low , high ;
    printf("합산 점수의 하한선을 입력해주세요 :");
    scanf("%f",&low);
    printf("합산 점수의 상한선을 입력해주세요 :");
    scanf("%f",&high);
    printf("\n--------------검색 결과-------------\n");
    printf("N0. 이름   학번      중간고사 기말고사 과제 성적\n");
    printf("===============================================\n");
    for(int i=0;i<count;i++){
        if(arr[i] == NULL) continue;
        float total = arr[i]->midterm +  arr[i]->final + arr[i]->hw;
        if(total >= low && total <= high)
            printf("%2d. %3s %8d  %4.1f     %4.1f     %4.1f   %c\n",i+1,arr[i]->name,arr[i]->id,arr[i]->midterm,arr[i]->
            final,arr[i]->hw,arr[i]->grade);
    }
}
```
</details>

구조체 mid, final, hw 멤버를 이용한 검색 기능이다.   
검색하고 싶은 범위의 하한선과 상한선을 입력 받는다. 이후 mid, final, hw 세 멤버의 값을 합하고 합산한 값이 하한선과 상한선 사이에 위치할 경우 해당 구조체의 데이터들을 출력하게 된다. 실행 결과는 다음과 같다.
   
![](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/SearchTotal.PNG?raw=true)

## searchGrade

<details> 
<summary>코드</summary>

```c
void searchGrade(Stu* arr[],int count){
    char grade;
    printf("검색할 성적(grade)을 입력해주세요 :");
    getchar();
    scanf("%c",&grade);
    getchar();
    printf("\n--------------검색 결과-------------\n");
    printf("N0. 이름   학번      중간고사 기말고사 과제 성적\n");
    printf("===============================================\n");
    for(int i=0;i<count;i++){
        if(arr[i] == NULL) continue;
        if(arr[i]->grade == grade)
            printf("%2d. %3s %8d  %4.1f     %4.1f     %4.1f   %c\n",i+1,arr[i]->name,arr[i]->id,arr[i]->midterm,arr[i]->
            final,arr[i]->hw,arr[i]->grade);
    }
}
```
</details>

구조체 grade 멤버를 이용한 검색 기능이다.   
검색할 grade를 입력 받고 grade 멤버와 비교하여 같다면 해당 구조체의 데이터들을 출력을 하게 된다. scanf로 입력을 받기 때문에 getchar()를 이용하여 버퍼를 지워줌으로써 입력 받은 grade와 grade 멤버의 값을 비교할 수 있게 하였다. 실행 결과는 다음과 같다.
   
![](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/SearchGrade.PNG?raw=true)
 