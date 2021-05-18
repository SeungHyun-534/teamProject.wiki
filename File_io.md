# File io

프로그램을 통해 얻은 데이터 텍스트의 형태로 저장하고 불러올 수 있는 기능이다.
   
[save](https://github.com/SeungHyun-534/teamProject/wiki/File_io#save)   
[load](https://github.com/SeungHyun-534/teamProject/wiki/File_io#load)

## save

<details> 
<summary>코드</summary>

```c
void save(Stu* arr[], int count){
    FILE *f;
    f = fopen("Student.txt","w");
    
    for(int i=0; i<count; i++){
        if(arr[i] == NULL) continue;
        fprintf(f,"%s %d %f %f %f %c\n",arr[i]->name, arr[i]->id, arr[i]->midterm,arr[i]->final,arr[i]->hw,arr[i]->grade);
    }
    fclose(f);
    printf("=> 저장됨\n");
}
```
</details>

데이터를 텍스트 형태로 저장할 수 있다. 동적 할당으로 구조체를 만들었기 때문에 arr[]배열이 NULL byte라면 존재하지 않는 기록으로 취급한다. 실행 결과는 다음과 같다. 2번째 사진은 텍스트 형태로 저장된 데이터이다.
   
![](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/save.PNG?raw=true) ![](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/FileResult.PNG?raw=true)

## load

<details> 
<summary>코드</summary>

```c
int load(Stu* arr[]){
    int count=0;
    FILE * f;
    f = fopen("Student.txt","r");
    if( f == NULL){
        printf("=> 파일 없음\n\n");
        return count;
    }
    else{
        while(1){
        arr[count] = (Stu*)malloc(sizeof(Stu));
        fscanf(f,"%s %d %f %f %f %c",arr[count]->name, &arr[count]->id, &arr[count]->midterm,&arr[count]->final,&arr[count]->hw,&arr[count]->grade);
        if(feof(f)) break;
        count++;
        }
        fclose(f);
        printf("=> 로딩 성공!\n\n");
        return count;
    }
}
```
</details>

프로그램을 실행시켰을 때 데이터가 저장된 파일이 존재한다면 파일을 이용하여 포인터 구조체 배열에 저장을 한다. 저장 방식은 Create에서 했던 방식처럼 동적 할당을 통해 하게 된다. 데이터를 불러온 횟수를 return 값으로 한다. 즉, 학생 4명의 이름, 학번, 중간, 기말, 과제, 등급의 데이터가 파일에 존재했다면 4가 return이 된다. 만약 파일이 존재하지 않는다면 0을 return하게된다. 실행 결과는 다음과 같다.
   
![](https://github.com/SeungHyun-534/teamProject/blob/master/screenshots/load.PNG?raw=true)