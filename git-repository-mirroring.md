### 저장소 리파짓토리 복사해오기
## A리파짓토리를 B로 옮기기  
1. git bash를 연다  
2. A를 clone받기  
```
git clone --bare [A주소]
```
3. 폴더 이동하고 B에 푸시하기
```
cd [A 폴더]
git push --mirror [B주소]
```
4. 임시 로컬 저장소A를 지우기
```
cd ..
rm -rf [A 폴더]
```
---
### 큰 파일을 포함하는 리파짓토리 미러링하기  
1. git bash를 연다  
2. A를 clone받기  
```
git clone --bare https://[A주소]
```
3. 폴더 이동
```
cd [A주소.git]
```
4. Pull in the repository's git large file storage objects
```
git lfs fetch --all
```
5. 새 리파짓토리로 mirror-push
```
git push --mirror https://[B주소]
```
6. 큰 파일 푸시푸시
```
git lfs push --all https://[B 주소]
```
7. 이전에 A 폴더 지우기
```
cd ..
rm -rf [A폴더]
```
[Duplicating a repository](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/duplicating-a-repository)
