# Auto Assign 설정

### 1. 아래 사이트에 들어가서 Add to Github 버튼을 누릅니다.

https://probot.github.io/apps/auto-assign/

![image](https://user-images.githubusercontent.com/78677571/196018705-c3772fe8-661f-481f-ad77-2092acc11de3.png)


### 2. 추가할 oranigation을 선택합니다

![image](https://user-images.githubusercontent.com/78677571/196018758-3b6a2326-8e2a-4d24-9968-6a42f08601cd.png)


### 3. 추가할 repository를 검색 후 추가합니다.

![image](https://user-images.githubusercontent.com/78677571/196018765-274550a5-7be9-441a-8f49-7d7475d1d4ae.png)


### 4. 목록에 추가된 걸 확인합니다.

![image](https://user-images.githubusercontent.com/78677571/196018771-cbcce179-41b7-479f-b752-78e31b06e7f7.png)


### 5. Update access를 눌러 업데이트 합니다.

![image](https://user-images.githubusercontent.com/78677571/196018776-066f5f2b-f9d3-4e7a-bad0-a57fabc4c46d.png)


## 6. 깃허브에 auto_assign.yml 파일을 추가합니다.

### 6-1. 깃허브 웹에서 바로 추가하는 방법

![image](https://user-images.githubusercontent.com/78677571/196018784-22db4adf-3848-4a79-8855-726162825130.png)


1. Create new file을 눌러

![image](https://user-images.githubusercontent.com/78677571/196018789-9a6acb35-17c9-43c6-9653-2a9863d27bea.png)


2. 직접 **auto_assign.yml** 이라는 파일을 만들고 내부에 코드를 추가합니다 (**파일명 중요!**)
- 코드
    
    ```yaml
    # Set to true to add reviewers to pull requests
    addReviewers: true
    
    # Set to true to add assignees to pull requests
    addAssignees: false
    
    # A list of reviewers to be added to pull requests (GitHub user name)
    reviewers:
      - MMMIIIN
      - dangsal
      - Guel-git
      - hwiwonK
      - seongmin221
    # A list of keywords to be skipped the process that add reviewers if pull requests include it 
    skipKeywords:
      - wip
    
    # A number of reviewers added to the pull request
    # Set 0 to add all the reviewers (default: 0)
    numberOfReviewers: 0
    ```
    

3. 커밋합니다.

![image](https://user-images.githubusercontent.com/78677571/196018795-4a7cbfb5-2806-4a51-9a1e-dfc7d2732a6e.png)


4. 완료 !

### 6-2. local 폴더에서 추가하는 방법

1. 해당 폴더를 열어줍니다 (초기 세팅중이라 아무것도 없음)

![image](https://user-images.githubusercontent.com/78677571/196018804-ff4cfd66-d72d-40ac-b9c5-73e9cf861430.png)


2. Shift + Command + . 눌러서 숨김파일을 보이게 합니다.

![image](https://user-images.githubusercontent.com/78677571/196018808-e30fe9d8-cb4f-4e1c-a2fd-be96536f03a1.png)


미리 추가하고 작성하는거라 살짝 지웠습니다 ^______^

3. **auto_assign.yml** 파일을 만듭니다 (**파일명 중요!**)
4. 내부에 코드를 작성합니다.

```yaml
# Set to true to add reviewers to pull requests
addReviewers: true

# Set to true to add assignees to pull requests
addAssignees: false

# A list of reviewers to be added to pull requests (GitHub user name)
reviewers:
  - MMMIIIN (예시)
  - 팀원의 깃허브 닉네임
  - 팀원의 깃허브 닉네임
  - 팀원의 깃허브 닉네임
  - 팀원의 깃허브 닉네임
# A list of keywords to be skipped the process that add reviewers if pull requests include it 
skipKeywords:
  - wip

# A number of reviewers added to the pull request
# Set 0 to add all the reviewers (default: 0)
numberOfReviewers: 0
```

<details>
<summary>깃허브 닉네임 보기</summary>

![image](https://user-images.githubusercontent.com/78677571/196018963-da277186-9bf7-4356-9e6e-c6d074c576dc.png)
    +) 깃허브 닉네임은 네모 그려진 부분입니다 !
    
    없다면

![image](https://user-images.githubusercontent.com/78677571/196018968-da520807-d876-48b4-ab87-f44ce5127843.png)


    요 부분입니다 ^_______^


</details>



   
5. 완료 !
    
![image](https://user-images.githubusercontent.com/78677571/196019062-38243353-1f4f-4aee-9f1d-6a80cfd1203d.png)
    

6. 커밋 합니다

untracked 파일이기 때문에

```bash
$ git add *
```

명령어가 먹질 않습니다

그래서

```bash
$ git add .github/auto_assign.yml
```

직접 add해야합니다.

![image](https://user-images.githubusercontent.com/78677571/196019004-591133e7-1d17-482c-903d-78cca6374228.png)


7. 원격에 push 합니다.
8. 설정 완료 !