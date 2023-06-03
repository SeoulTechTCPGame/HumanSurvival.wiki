## Content
* character.cs와 GameManager.cs 역할 정의 필요
* characterData와 CharacterStat의 역할 정의 필요
* GameManager 중복 로드 문제

# In Progress
* character.cs와 GameManager.cs 역할
  * character.cs: 캐릭터가 공통적으로 다뤄야 할 클래스
  * GameManager.cs: 인게임씬의 스크립트들을 연결 시켜주는 클래스
  * 변경된 정의에 맞게 리펙토링
* characterData와 CharacterStat의 역할
  * characterData: scriptableObject로 캐릭터 기본 스탯 설정용으로 사용 => 인게임 들어갈때 한번 사용
  * CharacterStat: Enum 배열로 이후 레벨업 등 스탯 수정 시 사용

***
# Participants
* [seong0929](https://github.com/seong0929)
* [Jeon-YJ1004](https://github.com/Jeon-YJ1004)
* [yhj0329](https://github.com/yhj0329)
* [pianoop](https://github.com/pianoop)

# Date
 2023.3.24, 오성혁