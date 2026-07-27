# AI 챔피언십 문제 풀이 환경 설치 가이드

> 5개 세트 × 3과목 = 15개 문제를 모두 풀기 위한 venv 환경 설정

---

## 1. 가상환경 생성 및 활성화

```bash
cd /home/claude/9_blue_test
python3 -m venv venv
source venv/bin/activate
```

## 2. 필수 라이브러리 설치

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### requirements.txt

```txt
# 과목1: 생성형AI콘텐츠 (그래프 시각화)
matplotlib>=3.7.0

# 과목2: 데이터분석
pandas>=1.5.0
numpy>=1.24.0
seaborn>=0.12.0
scipy>=1.10.0
statsmodels>=0.14.0
openpyxl>=3.1.0

# 과목3: 서비스구현자동화 (웹 자동화)
selenium>=4.10.0
webdriver-manager>=4.0.0

# 과목3: 웹앱 구축 (3,4,5세트)
flask>=2.3.0
dash>=2.14.0
dash-bootstrap-components>=1.5.0
plotly>=5.18.0
gunicorn>=21.2.0
```

## 3. 라이브러리별 용도

### 과목1 - 생성형AI콘텐츠 (총 5문제)
| 세트 | 주제 | 사용 라이브러리 |
|------|------|----------------|
| 1세트 | 청렴윤리 모니터링 대시보드 | matplotlib |
| 2세트 | 일자리정보 포털 UI/UX | matplotlib |
| 3세트 | 기본권침해 모니터링 대시보드 | matplotlib |
| 4세트 | 주민자치회 안내매뉴얼 | matplotlib |
| 5세트 | 안전점검보고서 시각화 | matplotlib |

**핵심 함수**: `matplotlib.pyplot` - 선/막대/파이 차트, annotate, subplot, legend 등

### 과목2 - 데이터분석 (총 5문제)
| 세트 | 주제 | 사용 라이브러리 |
|------|------|----------------|
| 1세트 | 112 민원현황 분석 | pandas, numpy, matplotlib, seaborn, scipy |
| 2세트 | 민원발생현황 상관분석 | pandas, numpy, matplotlib, seaborn, scipy |
| 3세트 | 국민신문고 민원현황 분석 | pandas, numpy, matplotlib, seaborn, scipy |
| 4세트 | 위험지역 이동평균 분석 | pandas, numpy, matplotlib, seaborn, scipy, statsmodels |
| 5세트 | 안전점검 민원현황 분석 | pandas, numpy, matplotlib, seaborn, scipy |

**핵심 패턴**:
- CSV/TXT/JSON/XLSX 파일 읽기 (`pd.read_csv`, `pd.read_json`, `pd.read_excel`)
- 기술통계 (`describe()`), 기초분석
- 상관분석 (`corr()`, `pearsonr`, `spearmanr`)
- 시각화 (matplotlib + seaborn)
- 이동평균, 정규화, 데이터 전처리

### 과목3 - 서비스구현자동화 (총 5문제)

| 세트 | 주제 | 유형 | 필수 라이브러리 |
|------|------|------|----------------|
| 1세트 | 민원접수 자동화 | Selenium + tkinter 콘솔 GUI | selenium, webdriver-manager |
| 2세트 | 민원접수 시스템 자동화 | Selenium + JSON 저장 | selenium, webdriver-manager |
| 3세트 | 기본권침해 모니터링 시스템 | Selenium + **Flask 웹 대시보드** | selenium, flask, chart.js |
| 4세트 | 위험지역 모니터링 대시보드 | Selenium + **Dash 대시보드** | selenium, dash, plotly |
| 5세트 | 안전점검 모니터링 대시보드 | Selenium + **Dash 대시보드** | selenium, dash, plotly |

#### 과목3 상세: 웹앱 구축 문제 (3, 4, 5세트)

**3세트 - Flask 기반 기본권침해 모니터링 대시보드**
- `app.py` → Flask 서버 (포트 5000)
- `templates/index.html` → Chart.js 막대/꺾은선 그래프
- Selenium으로 수집한 CSV 데이터를 Flask API가 제공
- `GET /api/complaints` → JSON 응답

**4세트 - Dash 기반 위험지역 모니터링 대시보드**
- `app.py` → Dash 애플리케이션 (포트 8050)
- Plotly 그래프 + `dcc.Dropdown` 필터
- Selenium으로 수집한 JSON 데이터를 Dash에서 로드
- `dcc.Interval`로 실시간 데이터 새로고침

**5세트 - Dash 기반 안전점검 모니터링 대시보드**
- `app.py` → Dash 애플리케이션 (포트 8050)
- Plotly 그래프 + `dcc.Interval` 자동 새로고침
- Selenium으로 수집한 JSON 데이터를 Dash에서 로드
- `html.Div` + `dcc.Graph` 동적 업데이트

**핵심 패턴**:
- Chrome WebDriver 자동 관리 (`Service`, `ChromeDriverManager`)
- 요소 탐색 (`find_element(By.CSS_SELECTOR/XPATH/ID/NAME)`)
- 값 입력 (`send_keys`), 클릭 (`click`)
- JavaScript 실행 (`execute_script`)
- 대기 (`WebDriverWait`, `expected_conditions`)
- 파일 업로드 (`InputKeys` 활용)
- Flask/Dash로 수집 데이터 시각화 대시보드 구축

## 4. Chrome/Chromium 브라우저 설치 (과목3 필요)

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y chromium-browser

# 또는 Chrome
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list
sudo apt update
sudo apt install -y google-chrome-stable
```

## 5. 한글 폰트 설치 (matplotlib 한글 깨짐 방지)

```bash
# Ubuntu/Debian
sudo apt install -y fonts-nanum
sudo fc-cache -fv
python -c "import matplotlib; print(matplotlib.get_cachedir())" | xargs rm -rf
```

## 6. 환경 검증

```bash
source venv/bin/activate

# 라이브러리 임포트 테스트
python -c "
import matplotlib
import pandas
import numpy
import seaborn
import scipy
import statsmodels
import openpyxl
from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from webdriver_manager.chrome import ChromeDriverManager
import flask
import dash
import plotly
print('All libraries imported successfully!')
print(f'matplotlib: {matplotlib.__version__}')
print(f'pandas: {pandas.__version__}')
print(f'numpy: {numpy.__version__}')
print(f'seaborn: {seaborn.__version__}')
print(f'selenium: {webdriver.__version__}')
print(f'flask: {flask.__version__}')
print(f'dash: {dash.__version__}')
print(f'plotly: {plotly.__version__}')
"
```

## 7. 외부 배포 설정

### Supabase (데이터베이스)

Selenium으로 수집한 데이터를 Supabase에 저장하고, 웹앱에서 API로 조회합니다.

```bash
pip install supabase
```

```bash
# .env 파일 생성
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your-anon-key
```

**테이블 구조:**
| 테이블 | 용도 | 사용 세트 |
|--------|------|----------|
| `complaints` | 민원접수 데이터 | 1,2,3세트 |
| `risk_zones` | 위험지역 데이터 | 4세트 |
| `safety_inspections` | 안전점검 데이터 | 5세트 |
| `analysis_results` | 분석 결과 저장 | 과목2 전반 |

### Vercel (Flask 웹앱 배포)

3세트 Flask 웹 대시보드를 Vercel에 배포합니다.

```
# 프로젝트 구조
vercel.json
app.py
requirements.txt
templates/
└── index.html
```

```json
// vercel.json
{
  "builds": [
    {
      "src": "app.py",
      "use": "@vercel/python"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "app.py"
    }
  ]
}
```

```bash
# 배포 명령어
npm i -g vercel
vercel --prod
```

### Netlify (Dash 대시보드 배포)

4,5세트 Dash 대시보드를 Netlify에 배포합니다.

```
# 프로젝트 구조
netlify.toml
app.py
requirements.txt
```

```toml
# netlify.toml
[build]
  command = "pip install -r requirements.txt"
  functions = "netlify/functions"

[functions]
  included_files = ["assets/**"]
```

```bash
# 배포 명령어
npm i -g netlify-cli
netlify deploy --prod
```

## 8. 문제 데이터 위치

```
test_sample/
├── 1세트_청렴윤리모니터링/
│   ├── 1과목_생성형AI(콘텐츠)/  → 문제지.pdf, 답안지.pdf, 해설.pdf
│   ├── 2과목_데이터분석/         → 문제지.pdf, 답안지.pdf, 해설.pdf + 공공데이터
│   └── 3과목_서비스구현(자동화)/ → 문제지.pdf, 답안지.pdf, 해설.pdf
├── 2세트_자치행정협력사업/  (동일 구조)
├── 3세트_가상기본법조항/    (동일 구조)
├── 4세트_안내매뉴얼연락처/  (동일 구조)
└── 5세트_안전점검보고서일관성/ (동일 구조)
```

## 9. 빠른 시작 (원커맨드)

```bash
cd /home/claude/9_blue_test
python3 -m venv venv && source venv/bin/activate
pip install --upgrade pip
pip install matplotlib pandas numpy seaborn scipy statsmodels openpyxl selenium webdriver-manager flask dash dash-bootstrap-components plotly gunicorn supabase
```
