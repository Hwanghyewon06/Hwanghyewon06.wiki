# C 언어 함수 종류

## 1. 반환값이 없는 함수
```markdown

```c
void sayHello() {
    printf("Hello!\n");
}
```

## 2. 반환값이 있는 함수
```c
int getNumber() {
    return 10;
}
```

## 3. 전달값이 없는 함수
```c
void showMenu() {
    printf("1. Start\n2. Exit\n");
}
```

## 4. 전달값이 있는 함수
```c
void greet(char name[]) {
    printf("Hi, %s!\n", name);
}
```

## 5. 반환값과 전달값이 있는 함수
```c
int add(int a, int b) {
    return a + b;
}
```
```