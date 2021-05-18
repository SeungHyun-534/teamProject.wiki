# File io

프로그램을 통해 얻은 데이터 텍스트의 형태로 저장하고 불러올 수 있는 기능이다.
save
load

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

파일을 존재
