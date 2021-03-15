## 도입목적
협업을 하면 개발자들마다 코딩스타일이 제각각임으로 코드의 가독성이 떨어진다. 
이러한 문제점을 해결하고자 코드 품질을 높이기 위해 google-checkstyle을 적용하려고 한다.

## 설정파일
intellij-java-google-style.xml 파일을 다운받아 intellij에 설정한다. (https://github.com/google/styleguide)

## 커스텀
다운받은 xml을 그대로 사용하기에는 불편한 부분이 있어 이를 수정해 주어야 한다. 

- `INDENT_SIZE, TAB_SIZE의 크기를 4`로 변경하여 들여쓰기 크기 및 탭 사이즈 변경한다.



## 참고문서
- [https://google.github.io/styleguide/javaguide.html](https://google.github.io/styleguide/javaguide.html)
- [https://naver.github.io/hackday-conventions-java/#import-grouping](https://naver.github.io/hackday-conventions-java/#import-grouping)

