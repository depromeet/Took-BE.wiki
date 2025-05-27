<h2>💡 AWS IPv4 과금 정책 변경 및 Private RDS 접근 방법</h2>
<h3>📌 배경</h3>
<p>2024년부터 AWS는 <strong>IPv4 주소를 사용하는 리소스에 대해 과금을 시작</strong>했습니다. 이에 따라 <strong>프리 티어를 사용하더라도 IPv4 주소가 할당되면 비용이 부과</strong>됩니다.</p>
<ul>
<li>
<p><strong>Public RDS</strong>는 자동으로 IPv4 주소가 할당되므로 과금 발생</p>
</li>
<li>
<p>이를 방지하기 위해 <strong>RDS를 Private 모드</strong>로 전환 필요</p>
</li>
</ul>
<hr>
<h3>🔒 문제점: Private RDS 접근 제한</h3>
<ul>
<li>
<p>Private RDS는 <strong>동일한 VPC 내부에서만 접근</strong> 가능</p>
</li>
<li>
<p>로컬 환경(Spring 서버, DataGrip 등)에서는 직접 접근 불가</p>
</li>
</ul>
<hr>
<h3>✅ 해결 방법: EC2 인스턴스를 통한 SSH 터널링</h3>
<p>로컬에서 Private RDS에 접근하기 위해 다음과 같은 경로로 접근을 우회합니다:</p>
<pre><code>로컬 PC → 같은 VPC 내 EC2 인스턴스(SSH 접속) → Private RDS
</code></pre>
<blockquote>
<p>EC2는 RDS와 동일한 VPC 및 서브넷에 위치해야 하며, 보안 그룹 설정도 허용되어 있어야 합니다.</p>
</blockquote>
<hr>
<h3>🛠 설정 가이드</h3>
<p>자세한 설정 방법은 아래 블로그를 참고하세요:</p>
<p>🔗 <a href="https://gamxong.tistory.com/148">RDS 프라이빗 설정 후, DataGrip과 로컬 spring ssh 연결</a></p>
<hr>
<h3>📂 참고 PR</h3>
<ul>
<li>
<p><a href="https://github.com/depromeet/16th-team2-BE/pull/10">[Feat] Private RDS 로컬 EC2 인스턴스 터널링 작업 by Lim-Changi · Pull Request #10</a></p>
</li>
</ul>
<hr>
<h3>🧾 요약</h3>

항목 | 설명
-- | --
문제 | Public RDS 사용 시 IPv4 과금 발생
해결 | RDS를 Private으로 설정 후 EC2 터널링 활용
조건 | EC2와 RDS는 같은 VPC 내 위치
추가 설정 | SSH 포워딩, 보안 그룹 설정 등 필요


<hr>
<p>필요 시 <code inline="">ssh -L</code> 포트포워딩 명령어 및 <code inline="">.ssh/config</code> 설정 방법도 추가할 수 있습니다.</p></body></html>아래는 해당 내용을 GitHub Wiki에 적합한 형식으로 정리한 문서입니다.

---

## 💡 AWS IPv4 과금 정책 변경 및 Private RDS 접근 방법

### 📌 배경

2024년부터 AWS는 **IPv4 주소를 사용하는 리소스에 대해 과금을 시작**했습니다. 이에 따라 **프리 티어를 사용하더라도 IPv4 주소가 할당되면 비용이 부과**됩니다.

* **Public RDS**는 자동으로 IPv4 주소가 할당되므로 과금 발생
* 이를 방지하기 위해 **RDS를 Private 모드**로 전환 필요

---

### 🔒 문제점: Private RDS 접근 제한

* Private RDS는 **동일한 VPC 내부에서만 접근** 가능
* 로컬 환경(Spring 서버, DataGrip 등)에서는 직접 접근 불가

---

### ✅ 해결 방법: EC2 인스턴스를 통한 SSH 터널링

로컬에서 Private RDS에 접근하기 위해 다음과 같은 경로로 접근을 우회합니다:

```
로컬 PC → 같은 VPC 내 EC2 인스턴스(SSH 접속) → Private RDS
```

> EC2는 RDS와 동일한 VPC 및 서브넷에 위치해야 하며, 보안 그룹 설정도 허용되어 있어야 합니다.

---

### 🛠 설정 가이드

자세한 설정 방법은 아래 블로그를 참고하세요:

🔗 [[RDS 프라이빗 설정 후, DataGrip과 로컬 spring ssh 연결](https://gamxong.tistory.com/148)](https://gamxong.tistory.com/148)

---

### 📂 참고 PR

* [\[Feat\] Private RDS 로컬 EC2 인스턴스 터널링 작업 by Lim-Changi · Pull Request #10](https://github.com/depromeet/16th-team2-BE/pull/10)

### 🧾 요약

| 항목    | 설명                             |
| ----- | ------------------------------ |
| 문제    | Public RDS 사용 시 IPv4 과금 발생     |
| 해결    | RDS를 Private으로 설정 후 EC2 터널링 활용 |
| 조건    | EC2와 RDS는 같은 VPC 내 위치          |
| 추가 설정 | SSH 포워딩, 보안 그룹 설정 등 필요         |
