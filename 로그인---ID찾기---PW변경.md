## ✔️ 로그인 / ID찾기 / PW변경
- 입력받은 정보가 DB의 회원 정보와 일치하면 해당 회원의 ID를 띄워주고, 일치하지 않으면 알림 텍스트를 띄워준다. ID찾기 후 PW변경으로 넘어가면 찾은 ID를 띄워준다.
- 입력받은 정보가 회원의 ID의 정보와 일치하면 회원가입 시 입력했던 질문을 띄워준다.
- 질문에 대한 답변이 DB의 정보와 일치하고, 비밀번호 유효성 검사를 통과하면 비밀번호 변경

### Code

<details>
<summary>LoginController.java</summary>

```java

public class LoginController implements Execute {

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		Cookie[] cookies = req.getCookies();
		
		if(cookies != null) {
			for(Cookie cookie : cookies) {
				if(cookie.getName().equals("memberId")) {
					req.setAttribute("memberId", cookie.getValue());
				}
			}
		}
	
		req.setAttribute("memberId", req.getParameter("memberId"));
		req.getRequestDispatcher("/app/member/login.jsp").forward(req, resp);
	}
}

```

</details>

<details>
<summary>LoginOkController.java</summary>

```java

public class LoginOkController implements Execute {
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		MemberDAO memberDAO = new MemberDAO();
		MemberDTO memberDTO = new MemberDTO();
		int memberNumber = 0;
		String remember = req.getParameter("loginKeep");
		
		String memberId = req.getParameter("memberId");
		String memberPassword = req.getParameter("memberPassword");
		String path = null;
		HttpSession session = req.getSession();
		
		memberDTO.setMemberId(memberId);
		memberDTO.setMemberPassword(memberPassword);
		
		memberNumber = memberDAO.login(memberDTO);
	      
		if(memberNumber == -1) {
			path = "/member/login.me";
		} else {
			path = "/main.main";
			session.setAttribute("memberNumber", memberNumber);
		}
		
		
		if(remember != null) {
			Cookie cookie = new Cookie("memberId", memberId);
			cookie.setMaxAge(60 * 60 * 24);
			resp.addCookie(cookie);
		}
		resp.sendRedirect(path);
	}
}


```

</details>

<details>
<summary>FindIdOkController.java</summary>

```java

public class FindIdOkController implements Execute {
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		MemberDAO memberDAO = new MemberDAO();
		MemberDTO memberDTO = new MemberDTO();
		Map<String, String> map = new HashMap();

		String memberName = req.getParameter("memberName");
		String memberBirth = "";
		String memberPhoneNumber = req.getParameter("memberPhoneNumber");

		req.getParameter("memberBirth");
		for (int i = 0; i < req.getParameter("memberBirth").length(); i++) {
			if (i == 4 || i == 6) {
				memberBirth += '-';
			}
			memberBirth += req.getParameter("memberBirth").charAt(i);
		};

		map.put("memberName", memberName);
		map.put("memberBirth", memberBirth);
		map.put("memberPhoneNumber", memberPhoneNumber);

		resp.setContentType("text/html; charset=utf-8");

		PrintWriter out = resp.getWriter();
		out.print(memberDAO.findId(map));
		out.close();
	}
}

```

</details>

<details>
<summary>FindPwOkController.java</summary>

```java

public class FindPwOkController implements Execute {
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		req.setCharacterEncoding("utf-8");
		MemberDAO memberDAO = new MemberDAO();
		MemberDTO memberDTO = new MemberDTO();
		Map<String, String> map = new HashMap();

		String memberId = req.getParameter("memberId");
		String memberName = req.getParameter("memberName");
		String memberBirth = "";
		String memberPhoneNumber = req.getParameter("memberPhoneNumber");

//		'19990101' 같은 형식으로 받은 생년월일을 '1999-01-01'로 바꿔준다.
//		DB에 들어있는 형식과 같아야한다. '1999.01.01'(X)
		req.getParameter("memberBirth");
		for (int i = 0; i < req.getParameter("memberBirth").length(); i++) {
			if (i == 4 || i == 6) {
				memberBirth += '-';
			}
			memberBirth += req.getParameter("memberBirth").charAt(i);
		};

		map.put("memberId", memberId);
		map.put("memberName", memberName);
		map.put("memberBirth", memberBirth);
		map.put("memberPhoneNumber", memberPhoneNumber);

		String memberAsk = memberDAO.findPw(map);

                // 비밀번호 찾기 질문을 가져옴.
		req.setAttribute("memberAsk", memberAsk);

		req.getRequestDispatcher("/app/member/findPwAsk.jsp").forward(req, resp);
	}
}

```

</details>

<details>
<summary>ChangePwOkController.java</summary>

```java

public class ChangePwOkController implements Execute {
	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		MemberDAO memberDAO = new MemberDAO();
		MemberDTO memberDTO = new MemberDTO();
		req.setCharacterEncoding("utf-8");

		String memberPassword = req.getParameter("memberPassword");

		memberDTO.setMemberAsk(req.getParameter("memberAsk"));
		memberDTO.setMemberAnswer(req.getParameter("memberAnswer"));
		memberDTO.setMemberPassword(req.getParameter("memberPassword"));

		memberDAO.changePw(memberDTO);

		resp.sendRedirect("/member/login.me");
	}
}

```

</details>

<details>
<summary>findId.js</summary>

```javascript

let $prevBtn = $(".button1");
let $nextBtn = $(".button2");

let nameInput = $("#name");
let birthInput = $("#birth");
let phoneNumberInput = $("#phoneNumber");

let checkIdMsg = $(".id-msg");

// 이름, 생년월일, 전화번호 input에 정보입력.
// '다음' 버튼 클릭하면 3개의 값이 DB의 회원정보와 일치하는지 확인.
// 일치하면 .id-msg에 "아이디는 {memberId} 입니다."라는 텍스트 표시.
// 일치하지 않으면 "입력하신 정보와 일치하는 회원이 없습니다."라는 텍스트 표시.

$nextBtn.on("click", function() {
	
	$.ajax({
	  url: '/member/findIdOk.me',
      type: 'POST',
      data: {
        memberName: $("#name").val(),
        memberBirth: $("#birth").val(),
        memberPhoneNumber: $("#phoneNumber").val()
      },
      success: function(result) {
        $(".id-msg").text("아이디는 " + result + "입니다.");
		// 아이디찾기 성공 후 '로그인'/'비밀번호찾기' 버튼을 누르면 해당 url에 memberId 추가
		$(".login-btn").attr("href", "/member/login.me?memberId=" + result);
		$(".changePw-btn").attr("href", "/member/findPw.me?memberId=" + result);
		},
		error: function(a, b, c) {
			console.log(c);
		}

	});
});

```

</details>

<details>
<summary>findPwAsk.js</summary>

```javascript

let $checkPw = $("#check-pw-msg");
let $checkPw2 = $("#check-pw-msg2");
let $checkAnswer = $("#check-answer-msg");
let $pwInput = $("#password");
let $pwInput2 = $("#password2");
let $answerInput = $("#answer");

// 답변 ajax를 이용하여 일치, 불일치 판단후 답변 밑 span에 알려주기
$answerInput.on("blur", function () {
  // ajax 이용하여 답변 일치 불일치 확인
	$idInput.on('change', function() {
	
	$.ajax({
		url : '/member/findPwAskOk.me',
		type : 'post',
		data : {memberAnswer : answer},
		success : function(result) {
			$checkAnswer.text(result);
		},
		error : function(a, b, c) {
			console.log(c);
		}
	});
});
});


// 비빌번호 검사
const regex =
  /^(?=.*[a-zA-Z])(?=.*\d)(?=.*[!@#$%^&*()_+])[a-zA-Z\d!@#$%^&*()_+]{8,}$/;

// 비밀번호 정규식 8자 이상, 영어 숫자 특수문자 하나 이상 포함
$pwInput.on("blur", function () {
  if (regex.test($(this).val())) {
    $checkPw.text("사용 가능한 비밀번호입니다.");
    // 비밀번호 일치 검사(1차 정규식 통과한 후에만 일치 검사)
    $pwInput2.on("blur", function () {
      if ($(this).val() != $pwInput.val()) {
        $checkPw2.text("비밀번호가 일치하지 않습니다.");
      } else {
        $checkPw2.text("비밀번호가 일치합니다.");
      }
    });
  } else {
    $checkPw.html(
      "사용 불가능한 비밀번호입니다. <br>영어, 숫자, 특수문자를 포함하여 8글자 이상 작성하세요!"
    );
  }
});


```

</details>



