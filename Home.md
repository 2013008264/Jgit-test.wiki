### In progress
 * Testing.. Testing ... Testing...
	 * 이미지 migration 을 추가 한 뒤 Test 해 본 project
		 * photo-fe / webapp
			 * 대부분의 review 가 current 상태인 project.
			 * 여기서 몇가지 이슈가 새로 등장.
				 * `diff <commit>...<commit>` 으로 diff 를 추출해야하는데, commit log 가 복잡하면, old commit이 commit 마다 달라짐..
				 * 현재는 그냥 db 에서 base commit id 로 하고 있긴 한데, 가끔 오차 발생. 
				 * 다만, 다른 프로젝트에서는 대부분, commit 이 PRIOR 상태인 곳에 review 가 달려있기 때문에, 비율상으로는 굉장히 적다.
		 * commonPlatform / cbox.ui
			 * 결과는 commit 이 남아있지 않은 것 빼고 전부 migration.
			 * 이미지도 5개 밖에 안됨.
		 * dlab / hive (이미지 1000개... ㅋㅋㅋㅋㅋㅋ)
			 * 알고보니 pr 의 이미지를 전부 가지고 있던 이 곳..
			 * 서버에서 테스트 하기 전에 local 에서 테스트하려고, 자동으로 이미지를 다운받는 프로그램까지 만들어서 이미지를 다운받음.......
			 * 덕분에 regular expression pattern matching 을 조금 손볼 수 있던 기회가 되었음.
				 * `(![](/files/7728))` 이런 경우..라던가.. 이걸 7728) 로 받아들여서 오류를 뱉어버렸음.. 
				 * `![](/files/7728) blah blah~~` 이런 경우 blah blah 가 짤렸었음.
				 * 이런 경우들을 고침.
			 * 이미지 업로드가 느리다보니, (개당 9초, push 의 1.5 배) 이미지 migration 의 추가 후 느려짐을 뼛속까지 느낄 수 있는 test case...
			 * 현재는 이미지 업로드는 잘 된다. 아직까지 예외 케이스나 오류 메시지를 받지 못했음.
			 * ![image-20180808-105449-742.png](/files/0a7056be-64f4-1ba2-8165-173e608b7940)
			 * ![image-20180808-110700-268.png](/files/0a7056be-64f4-1ba2-8165-17498616476c)

	# Options
	### Extracting file diff
	
	* File line to hunk 에서, diff 만 같으면, 오차를 발생시키지 않는다.
	* Local git 의 diff 와 github 의 diff 의 차이는 거의없다. (차이가 가끔 있지만, version 차이라 그런지 1줄을 넘어간 case 를 본적이 없음. cbox.ui 기준으로는 diff 가 다른 case 는 아예 없었음.)
	* 여러가지 방법을 모색해보았지만, 멘탈의 붕괴.
		* git의 diff code 를 보고, 알고리즘을 확인 후 커스터마이징 해볼까 란 생각에 코드를 보았지만 diff.c 하나에 5800줄 ~~(필드란.....)~~~
		* Jgit 의 DiffFormatter code 를 보고, format 에 영향을 줄 수 있는 옵션을 바꾸어보았지만, 무언가가 같아지면 무언가는 오히려 달라지는 이상한 결과	
	* 해서 git 을 fork 후 diff 를 호출하는 방법은 option 으로 넣을...생각입니다.
		* 단점으로는... git 이 명령어를 사용할 때마다 config.lock, index.lock 같은걸 사용하다 보니, 충돌이 날 수 있다는 것 정도.. (알 수 없는 스케쥴러..)
		* 하지만 linear 로 수행 되어서, hive, cbox.ui를 test 할 때는 이런 일이 일어나지 않았습니다.


	### 혼자하는 잡 생각들 ...
	 * Test 가 너무 오래걸린다.. (~~으아아~~)
	 * 예외 케이스는 안나오는 경우가 더 많다.
	 * 추가적으로 또 무엇을 하면 될까???.. 크흠...


### [결과](https://oss.navercorp.com/yd-lee/hive.test/pulls?q=is%3Apr+is%3Aclosed)
### [Image 예시](https://oss.navercorp.com/yd-lee/hive.test/pull/446)

* Pattern matching 시 db 에 image 정보가 없는 경우에 대한 처리 ==> `<img src = "null">` 으로 ..
* 최대한 예외 처리를 다 했다고 생각했으나.. db 에 image 정보가 없는 경우를 생각하지 않아서 간밤에 index error 를 뱉음... ( 해결함 )
* 그 이후로는 linear 하게 쭉 처리 되었음.

### 참고사항
 * Git diff 를 fork exec 으로 하여서 정확도가 아주 높은편입니다 (한 페이지에 가끔 보이던게 프로젝트에 가끔 보인다). 또 이것 때문에, 조금 느려지지만 이미지에 비하면... 아무것도 아닙니다.
 * Image 가 많아지면, 기하 급수적으로 느려집니다.
 * 하지만, 다른 project들에 대해서, 첨부파일 개수를 검색했을 때, hive 만큼 높은 비율로 이미지를 올린 곳은 없었습니다.
	 * 일단 pull_request 와, review_comment 통틀어 attachment 개수가 1765개인데,  dlab/hive 출신이 980개,
	 * ![image-20180808-155616-668.png](/files/0a705587-64f4-1d95-8165-18525b8f6872)

### 현재까지 테스트 진행상황
<img src="/files/0a705587-64f4-1d95-8165-1859eefa7594" width="700">