🔹 에러 원인

Vite 프로젝트의 기본 빌드 결과물 폴더는 보통 dist이지만,
일부 설정(예: vite.config.js에서 build.outDir = 'build')이나 프레임워크 설정에 따라
build 폴더가 생성되기도 함.
그런데 Vercel이 자동으로 dist 폴더를 찾도록 설정되어 있으면,
빌드 완료 후 build 폴더를 인식하지 못해 다음과 같은 에러가 발생함 👇

Error: No Output Directory named "dist" found after the Build completed.

🔹 해결 방법

**Vercel Dashboard → Project Settings → Build & Deployment → Output Directory 이동**

기존 값인

`dist`

을 삭제하고 아래처럼 변경

`build`


저장 후 다시 배포

✅ 요약

❗️Vercel이 기본적으로 dist 폴더를 찾는데,
실제 빌드 결과물은 build 폴더로 생성되어 경로 불일치 발생
→ Output Directory를 build로 변경하면 해결됨

<img width="1512" height="982" alt="Screenshot 2025-10-10 at 3 22 00 AM" src="https://github.com/user-attachments/assets/14e1f895-8063-42c9-8293-149005f60b47" />