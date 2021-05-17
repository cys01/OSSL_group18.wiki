&nbsp;&nbsp;&nbsp;도서관리 프로그램 제작        <!--- nbsp; is white space for indentation -->
===========================
<p align="center"><img src = "https://cdn.pixabay.com/photo/2018/04/25/08/41/books-3348990__340.jpg" /></p></br>

0. 주제 설명
---
> 도서관에서 도서를 검색하거나 대출할 때 필요한 요소들을 CRUD 및 검색 기능을 연동하고, 외부 파일에 저장 및 불러오기 기능을 통해 비휘발적인 데이터로써 운용하도록 만든 프로젝트입니다.

1. C파일 구성
------------
> books.h
> * 프로그램의 헤더파일로 구조체가 들어있으며 books.c에 사용될 함수들이 정의되는 공간이다. 
> * stdio.h의 헤더파일이 포함되어 있어서 향후 사용될 books.c에 다시 포함 시킬 필요가 없게 된다. 

> books.c
> * 프로그램에 사용될 함수들이 들어갈 공간이다. 
> * books.h를 헤더파일로 포함시킨다. 
> * createBooks(), readBooks(), updateBooks(), deleteBooks()의 함수가 정의되어 있다. 

> index.c
> * 실질적으로 프로그램을 구동시킬 수 있게 만드는 파일이다. 
> * books.c에서 정의된 함수들을 토대로 메뉴들 중 하나를 선택하면 실행될 내용을 구성하는 공간이다.  

2. 구조체 설명
-------------
> * 구조체에 저장되는 변수들의 자료형과 그 내용은 다음과 같다.
>> * name(문자열) : 책의 제목(이름)을 저장합니다.
>> * auth(문자열) : 책의 저자를 저장합니다.
>> * genre(문자열) : 책의 장르를 저장합니다.
>> * borrDate(문자열) : 책을 빌린 날짜를 저장합니다. 책이 대출 중이 아닌 경우에는 00000000의 값을 가집니다. 이를 통해 연체 여부를 확인할 수 있습니다.
>> * borrAble(정수형) : 책이 대출 중인지를 확인합니다. 1인 경우 대출 가능하고, 0인 경우 누군가 대출했음을 의미합니다. -1인 경우 삭제된 데이터를 의미합니다.

3. 함수 설명
------------
> createBooks() - *담당자 : 신지수 (2021.05.07)*
> * 구조체에 정보를 입력하는 함수이다. 
> * 책 이름, 저자, 장르, 대출 날짜, 대출 여부들을 물어보며 돌아온 답변을 구조체에 저장한다. 
>   * 책 이름, 저자, 장르의 경우 공백을 포함하여 문자열을 입력받아 저장한다. 
>   * 대출날짜의 같은 경우도 숫자들을 문자열로 받아낸다.
>   * 대출 여부의 경우 1 또는 0 이므로 %d를 이용한다.
> ![CRUD_Create](/cys01/OSSL_group18/blob/main/screenshots/CRUD_Create.png)


> readBooks() - *담당자 : 최윤성 (2021.05.08)*
> * 구조체에 저장된 정보를 출력하는 함수이다.
> * 구조체로부터 책 이름, 저자, 장르, 대출 날짜, 대출 여부의 순서대로 데이터를 출력한다.
> * 단, deleteBooks함수를 통해 대출 여부의 값이 -1이 된 경우, 삭제된 것으로 판단하여 조회하지 않는다.
> ![CRUD_Read](/cys01/OSSL_group18/blob/main/screenshots/CRUD_Read.png)


> updateBooks() - *담당자 : 신지수 (2021.05.07)*
> * 구조체에 저장된 정보를 수정하는 함수이다. 
> * 수정할 책 이름, 저자, 장르, 대출 날짜, 대출 여부들을 물어보며 돌아온 답변을 구조체에 저장한다. 
>   * 책 이름, 저자, 장르의 경우 공백을 포함하여 문자열을 입력받아 저장한다. 
>   * 대출날짜의 같은 경우도 숫자들을 문자열로 받아낸다.
>   * 대출 여부의 경우 1 또는 0 이므로 %d를 이용한다.
> ![CRUD_Update](/cys01/OSSL_group18/blob/main/screenshots/CRUD_Update.png)


> deleteBooks() - *담당자 : 신지수 (2021.05.07)*
> * 구조체에 저장한 내용을 삭제하는 함수로 실행하기전에 여부를 물어본다.
> * 삭제여부가 정해지면 구조체에 저장된 값 중 대출 여부의 값을 가져와 -1로 바꾼다. 
> ![CRUD_Delete](/cys01/OSSL_group18/blob/main/screenshots/CRUD_Delete.png)
> ![CRUD_Delete_result](/cys01/OSSL_group18/blob/main/screenshots/CRUD_Delete_result.png)


> saveBooks() - *담당자 : 최윤성 (2021.05.14)*
> * 구조체에 저장된 데이터 중 대출 여부가 -1(삭제됨)이 아닌 값을 txt 텍스트 파일에 저장한다.
> * 텍스트 파일에는 name(문자열)`;`auth(문자열)`;`genre(문자열)`;`borrDate(문자열)`;`borrAble(정수형)의 포맷으로 저장된다.
> ![CRUD_Save](/cys01/OSSL_group18/blob/main/screenshots/CRUD_Save.png)


> loadBooks() - *담당자 : 최윤성 (2021.05.14)*
> * txt 텍스트 파일로부터 name(문자열)`;`auth(문자열)`;`genre(문자열)`;`borrDate(문자열)`;`borrAble(정수형)의 포맷으로 데이터를 읽는다.
> * name, auth, genre, borrDate 데이터는 구분문자인 `;`가 나오기 전까지의 모든 값들을 입력받고, %*c로 `;`를 제거하면서 차례로 다음 값들을 읽어 들인다.
> * 예외적으로 정수형인 borrAble만 `%d`으로 입력 받는다.
> ![CRUD_Load](/cys01/OSSL_group18/blob/main/screenshots/CRUD_Load.png)


> searchName() - *담당자 : 신지수 (2021.05.16)*
> * string.h 에 포함된 strstr 함수를 이용해서 구조체에 저장된 제목 문자열 속 찾고자 하는 문자열을 찾는다.
> * 만약 문자열을 찾으면 foundNmame에 저장하고 값을 확인하여 찾았는지를 확인한다.
> * 값을 찾았을 경우 해당 구조체 배열에 저장된 책의 이름, 장르, 저자, 대출 날짜와 대출 여부를 출력한다. 
> ![CRUD_name](/cys01/OSSL_group18/blob/main/screenshots/CRUD_name.png)


> searchAuthor() - *담당자 : 신지수 (2021.05.16)*
> * string.h 에 포함된 strstr 함수를 이용해서 장르 구조체에 저장된 문자열 속 찾고자 하는 문자열을 찾는다.
> * 만약 문자열을 찾으면 foundNmame에 저장하고 값을 확인하여 찾았는지를 확인한다.
> * 값을 찾았을 경우 해당 구조체 배열에 저장된 책의 이름, 장르, 저자, 대출 날짜와 대출 여부를 출력한다. 
> ![CRUD_author](/cys01/OSSL_group18/blob/main/screenshots/CRUD_auth.png)


> searchGenre() - *담당자 : 신지수 (2021.05.16)*
> * string.h 에 포함된 strstr 함수를 이용해서 구조체에 저장된 제목 문자열 속 찾고자 하는 문자열을 찾는다.
> * 만약 문자열을 찾으면 foundNmame에 저장하고 값을 확인하여 찾았는지를 확인한다.
> * 값을 찾았을 경우 해당 구조체 배열에 저장된 책의 이름, 장르, 저자, 대출 날짜와 대출 여부를 출력한다.
> ![CRUD_genre](/cys01/OSSL_group18/blob/main/screenshots/CRUD_genre.png)


> searchBorrow() - *담당자 : 최윤성 (2021.05.15)*
> * 대출 가능 여부가 "대출 가능"인 항목만을 필터링하여 출력한다.
> * borrAble의 값이 1인 경우 대출 가능이므로, 이 경우에만 데이터를 출력하되 처음 출력 시에는 목차와 함께 출력한다.
> * 하나도 찾지 못한 경우 **"대출 가능한 도서를 찾을 수 없습니다..."** 라는 문구를 출력한다.
> ![CRUD_borrow](/cys01/OSSL_group18/blob/main/screenshots/CRUD_borrow.png)


> searchOverdue() - *담당자 : 최윤성 (2021.05.15)*
> * 현재 날짜가 대출 날짜로부터 7일 이상 지난 경우, 즉 6일 내로 반납되지 못한 도서 목록들을 출력한다.
> * 현재 대출일로부터 6일이 지난 날짜와 현재 날짜를 비교하여 현재 날짜가 더 뒤에 있는 경우 연체로 취급하여 출력한다.
> * 현재 날짜가 임의의 한 도서의 대출 날짜보다도 앞에 있는 경우, **"현재 날짜가 대출 날짜보다 이전에 있습니다!"** 라는 문구를 출력한다. (시간 부합 오류)
> * 연체된 도서를 하나도 찾지 못한 경우 **"연체된 도서를 찾을 수 없습니다..."** 라는 문구를 출력한다.
> ![CRUD_overdue](/cys01/OSSL_group18/blob/main/screenshots/CRUD_overdue.png)