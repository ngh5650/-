# -
아무것도 모르는 상태에서 시작
import datetime  # 1. 날짜를 다루는 파이썬의 기본 도구를 가져옵니다.

# 2. 오늘 날짜를 '2026-05-26' 같은 예쁜 글자 모양으로 바꿉니다.
today = datetime.date.today().strftime("%Y-%m-%d")

# 3. 파일 이름을 '2026-05-26_일기.md' 형태로 만듭니다.
file_name = f"{today}_일기.md"

# 4. 그 이름으로 새 파일을 열어서(w) 내용을 작성합니다.
with open(file_name, "w", encoding="utf-8") as f:
    f.write(f"# 📔 {today} 오늘의 개발 일기\n\n")
    f.write("## 1. 오늘 한 일\n- 코딩스페이스에서 파이썬 시작!\n\n")
    f.write("## 2. 내일 할 일\n- 내일 치 잔디 심기\n")

print(f"🎉 성공! [{file_name}] 파일이 생성되었습니다.")