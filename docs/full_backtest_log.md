# 코인 자동매매 프로그램 백테스트 전체 실험 일지 (Q1 ~ Q11)

## 공통 백테스트 환경
* **거래소 및 상품:** 바이낸스 선물 (Binance Futures USDT-M)
* **수수료 적용:** VIP 0 기준 (지정가 Maker 0.02% / 시장가 Taker 0.05%)
* **자금 관리:** 초기 자본 $1,000, 레버리지 10배, 1회 거래당 1.0% ~ 1.5% 리스크 고정

---

## Q1 & A1. 기존 전략(v1.1) vs 개선안(v3-3 후보) 14일 비교

### 질문 및 실험 조건
* **테스트 기간:** 2026-11-09 19:35 ~ 2026-11-23 11:10 (최근 14일, BTCUSDT 5분봉 3,932캔들)
* **기존 전략 (v1.1):** EMA 9/21 크로스 + VWAP + RSI(35~65), 손익비 1:2.0 단일 익절
* **개선안 (v3-3 후보):** ADX(14) > 22 필터 + 종가-EMA21 괴리 $\le 1.5 \times \text{ATR}$ + 손익비 1:1.0 도달 시 50% 분할 익절 후 잔여 본절 이동(최종 익절 1:2.0)

### 백테스트 성과 비교표

| 지표 항목 | 1. 기존 전략 (v1.1) | 2. 개선안 (v3-3 후보) | 비교 및 개선 효과 |
| :--- | :---: | :---: | :--- |
| **총 진입 횟수** | 83회 | 17회 | 횡보장 노이즈 진입 약 80% 차단 |
| **승률 (Win Rate)** | 26.5% (22승 61패) | 58.8% (10승 7패) | 승률 +32.3%p 대폭 상승 |
| ㄴ 최종 익절(1:2.0) | 22회 | 5회 | 확실한 추세장에서만 끝까지 완주 |
| ㄴ 1차 익절 후 본절 | 0회 | 5회 | 되돌림 시 수익 보존 + 본절 방어 |
| ㄴ 전량 손절(SL) | 61회 | 7회 | 손절 빈도 61회 → 7회로 급감 |
| **본절 청산 횟수** | 0회 | 5회 | 되돌림 리스크 완벽 헤징 |
| **수익 팩터 (Profit Factor)** | 0.52 | 1.00 | 손익비 체질 개선 |
| **최대 낙폭 (MDD)** | 42.96% | 4.19% | 계좌 리스크 1/10 수준으로 안정화 |
| **최종 누적 수익률 (수수료 반영)** | -41.32% | -0.05% | 극심한 손실 구간을 원금 방어로 방어 |
| **최종 잔고 ($1,000 시작)** | $586.81 | $999.50 | +$412.69 우위 |

### 핵심 분석
* **ADX(14) > 22 필터:** 박스권 횡보장 가짜 돌파를 사전에 걸러내 진입 횟수를 80% 축소.
* **괴리도 필터 ($\le 1.5 \times \text{ATR}$):** 급등락 직후 추격 진입으로 인한 즉시 되돌림 손절 방지.
* **분할 익절 + 본절 이동:** 기존 전략이라면 전량 손절되었을 5건의 거래를 순수익 마감으로 전환.

---

## Q2 & A2. 개선안(v3-3) 변형 3종 비교 (30일 / 14일)

### 실험군 설계
* **기준안 (v3-3):** 5분봉 + ADX(14)>22 + 이격도 1.5*ATR + 1:1.0에서 50% 분할익절 후 진입가 본절
* **실험 A (수수료 보전 + 비중 조정):** 1차 익절 비중 60% 상향 + 본절 이동 시 왕복 수수료(0.1%) 버퍼 적용
* **실험 B (상위 추세 필터 추가):** 실험 A 조건 + 1시간봉 종가 > 1시간봉 EMA 50 필터
* **실험 C (타임프레임 전환):** 실험 B 조건을 15분봉 기준으로 실행

### [표 1] 최근 30일 전체 기간 (2026.10.24 ~ 2026.11.23)

| 실험군 | 총 진입 | 승률 | 최종 익절 (1:2.0) | 전량 손절 | 본절 청산 | 수익 팩터 (PF) | 최대 낙폭 (MDD) | 최종 누적 수익률 | 최종 잔고 ($1000 시작) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **기준안 (v3-3)**<br>5m + ADX22 + 50% 분할 + 진입가 본절 | 33회 | 39.4% (13승 20패) | 6회 | 20회 | 7회 | 0.43 | 17.53% | -17.53% | $824.68 |
| **실험 A (수수료 보전 + 60% 비중)**<br>v3-3 + 60% 익절 + 0.1% 버퍼 본절 | 33회 | 39.4% (13승 20패) | 3회 | 20회 | 10회 | 0.39 | 18.87% | -18.56% | $814.38 |
| **실험 B (A + 1시간봉 EMA50 추세)**<br>실험 A + 1H EMA50 필터 | 19회 | 36.8% (7승 12패) | 2회 | 12회 | 5회 | 0.37 | 13.50% | -12.23% | $877.70 |
| **실험 C (15분봉 전환 + B)**<br>15m 타임프레임 전환 | 4회 | 50.0% (2승 2패) | 1회 | 2회 | 1회 | 0.85 | 3.32% | -0.50% | $994.98 |

### [표 2] 최근 14일 기간 (2026.11.09 ~ 2026.11.23)

| 실험군 | 총 진입 | 승률 | 최종 익절 (1:2.0) | 전량 손절 | 본절 청산 | 수익 팩터 (PF) | 최대 낙폭 (MDD) | 최종 누적 수익률 | 최종 잔고 ($1000 시작) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **기준안 (v3-3)** | 17회 | 58.8% (10승 7패) | 5회 | 7회 | 5회 | 1.00 | 4.19% | -0.05% | $999.50 |
| **실험 A** | 17회 | 58.8% (10승 7패) | 2회 | 7회 | 8회 | 0.85 | 4.43% | -1.80% | $981.97 |
| **실험 B** | 11회 | 54.5% (6승 5패) | 2회 | 5회 | 4회 | 0.82 | 4.43% | -1.59% | $984.12 |
| **실험 C** | 2회 | 0.0% (0승 2패) | 0회 | 2회 | 0회 | 0.00 | 3.32% | -3.32% | $966.83 |

### 퀀트적 시사점
* **실험 A:** 본절 이동 시 0.1% 버퍼를 두면 5분봉 자연 노이즈에 걸려 최종 2R 도달 포지션이 조기 청산됨(Premature Stop-out).
* **실험 B:** 1시간봉 EMA 50 필터는 역추세 진입을 차단해 MDD를 대폭 낮춤(버퍼 제거 시 14일 기준 +1.48% 달성).
* **실험 C:** 다중 필터와 15분봉 결합 시 조건이 지나치게 경직되어(Over-constrained) 표본 수 부족.

---

## Q3 & A3. 15분봉 기반 3대 매매 엔진 비교 (최근 60일)

### 실험 조건
* **테스트 기간:** 2026-09-24 11:45 ~ 2026-11-23 11:30 (60일, BTC 고점 $87,249 → 저점 $55,126 구간)
* **리스크:** 1회 거래당 1.0% 고정

### 3대 매매 엔진 백테스트 성과 비교표

| 매매 엔진 | 총 진입 횟수 | 승률 (Win Rate) | 수익 팩터 (PF) | 최대 낙폭 (MDD) | 60일 누적 수익률 | 최종 잔고 ($1000 시작) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **엔진 1: 변동성 돌파 + 트레일링**<br>20캔들 고저 돌파 + ADX>20 + 2.5ATR 트레일링 | 176회 | 29.0%<br>(51승 125패) | 0.55 | 37.92% | -35.12% | $648.81 |
| **엔진 2: 추세 눌림목 진입**<br>EMA 20/50/200 정배열 + 터치 반등 + RR 1:2.5 | 127회 | 29.1%<br>(37승 90패) | 0.77 | 32.71% | -21.16% | $788.41 |
| **엔진 3: 볼린저밴드 + RSI 평균회귀**<br>1H EMA50 + 15m 밴드 재진입 + 20SMA 익절 | 15회 | 33.3%<br>(5승 10패) | 0.35 | 5.69% | -4.96% | $950.36 |

### 취약점 진단
* **엔진 1:** 15분봉 20캔들(5시간) 돌파 기준이 너무 짧아 가짜 돌파(Fakeout) 176회 발생.
* **엔진 2:** 1:2.5 손익비의 손익분기 승률(28.57%)을 소폭 넘겼으나 수수료 누적으로 마이너스 전환.
* **엔진 3:** 3중 필터로 MDD(5.69%) 방어력은 최우수였으나, 20 SMA 익절 폭이 작아 손익비 열위.

---

## Q4 & A4. 타임프레임 상향(4H 추세 + 1H 진입) 3종목 90일 검증

### 전략 설계
* **전략 A (평균회귀 개선판):** 4H 종가 > 4H EMA 100 + 1H 볼밴 하단 이탈 후 양봉 재진입 + RSI < 38 / 중심선 50% 분할익절 후 본절, 반대편 밴드 최종 익절
* **전략 B (깊은 눌림목 + 거래량):** 4H EMA 20 > EMA 50 + 1H EMA 50 터치 후 양봉 마감 + 거래량 $\ge 20\text{평균}$ / 손절 1.5*ATR, 익절 RR 1:2.5

### [전략 A] 4H 추세 + 1H 볼린저밴드/RSI 평균회귀 개선판

| 종목 구분 | 총 진입 횟수 | 승률 (Win Rate) | 수익 팩터 (PF) | 최대 낙폭 (MDD) | 90일 누적 수익률 | 최종 잔고 ($1000 시작) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **BTCUSDT** | 14회 | 71.4% (10승 4패) | 1.00 | 2.43% | -0.01% | $999.87 |
| **ETHUSDT** | 21회 | 66.7% (14승 7패) | 1.28 | 1.59% | +1.54% | $1,015.38 |
| **SOLUSDT** | 17회 | 64.7% (11승 6패) | 1.13 | 2.59% | +0.68% | $1,006.81 |
| **합산 포트폴리오 (3종목 통합)** | **52회** | **67.3% (35승 17패)** | **1.16** | **1.75%** | **+0.74%** | **$3,022.06** |

### [전략 B] 4H 추세 + 1H EMA 50 깊은 눌림목 + 거래량 필터

| 종목 구분 | 총 진입 횟수 | 승률 (Win Rate) | 수익 팩터 (PF) | 최대 낙폭 (MDD) | 90일 누적 수익률 | 최종 잔고 ($1000 시작) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **BTCUSDT** | 44회 | 36.4% (16승 28패) | 1.26 | 10.36% | +7.57% | $1,075.68 |
| **ETHUSDT** | 43회 | 34.9% (15승 28패) | 1.20 | 7.05% | +6.03% | $1,060.28 |
| **SOLUSDT** | 43회 | 37.2% (16승 27패) | 1.36 | 4.86% | +10.90% | $1,108.98 |
| **합산 포트폴리오 (3종목 통합)** | **130회** | **36.2% (47승 83패)** | **1.27** | **4.21%** | **+8.16%** | **$3,244.94** |

---

## Q5 & A5. 전략 B 메이저 4종목 및 타임프레임/리스크 비교 (90일)

### 3-케이스 최종 비교 (동시 최대 포지션 2개 제한)

| 케이스 | 타임프레임/리스크 | 진입 | 승률 | PF | MDD | 90일 수익률 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Case 1** | 1H / 1.5% | 129 | 35.7% | 1.25 | 21.48% | +32.55% |
| **Case 2** | 1H / 2.0% | 129 | 35.7% | 1.23 | 28.28% | +38.13% |
| **Case 3** | 30m / 2.0% | 246 | 30.1% | 0.86 ❌ | 56.87% | -34.78% ❌ |

### 종목별 PF (Case 1 기준)

| 종목 | PF | 판정 |
| :--- | :---: | :--- |
| **SOL** | 1.55 | ✅ 최우수 |
| **ETH** | 1.54 | ✅ 우수 |
| **BTC** | 1.40 | ✅ 안정 |
| **XRP** | 0.65 | ❌ 제외 권고 |

---

## Q6 & A6. 전략 B 3종목(BTC, ETH, SOL) 상세 성적 및 월별 추이 (90일)

### [최종 검증 리포트] 전략 B (BTC, ETH, SOL / 1H / 리스크 1.5%)

| 평가 지표 | 결과 수치 |
| :--- | :--- |
| **총 거래 횟수** | 112회 (40승 72패) |
| **최종 승률** | 35.71% |
| **수익 팩터 (PF)** | 1.17 |
| **최대 낙폭 (MDD)** | 18.89% |
| **최대 연속 손실** | 10연패 |
| **90일 누적 수익** | **+19.66% ($1,000 → $1,196.59)** |

### 종목별 상세 성과

| 종목 | 거래 횟수 | 승률 | 수익 팩터 (PF) | 순손익 |
| :--- | :---: | :---: | :---: | :---: |
| **BTCUSDT** | 43회 | 32.6% | 0.99 | -$5.67 |
| **ETHUSDT** | 42회 | 33.3% | 1.07 | +$33.57 |
| **SOLUSDT** | 27회 | 44.4% | 1.69 | +$168.69 |

### 월별 수익률 추이

| 월별 | 거래 횟수 | 순손익 |
| :--- | :---: | :---: |
| **2026-08** | 14회 | -$26.17 |
| **2026-09** | 32회 | -$21.45 |
| **2026-10** | 40회 | -$12.09 |
| **2026-11** | 26회 | **+$256.30** |

* **진단:** 전체 수익이 2026년 11월 급등장 및 SOL 한 종목에 편중되어 있으며, 8~10월 횡보장에서 3개월 연속 손실 및 10연패 구간이 확인됨.

<details>
<summary><b>▶ Q6 실행 파이썬 코드 펼치기 (클릭)</b></summary>

```python
import requests
import pandas as pd
import numpy as np
from datetime import datetime, timedelta

SYMBOLS = ['BTCUSDT', 'ETHUSDT', 'SOLUSDT']
INITIAL_BALANCE = 1000.0
RISK_PER_TRADE = 0.015
MAX_CONCURRENT_POS = 2
TAKER_FEE = 0.0005
MAKER_FEE = 0.0002
DAYS = 90

def fetch_klines(symbol, interval, days):
    url = "[https://fapi.binance.com/fapi/v1/klines](https://fapi.binance.com/fapi/v1/klines)"
    end_ms = int(datetime.utcnow().timestamp() * 1000)
    start_ms = int((datetime.utcnow() - timedelta(days=days + 15)).timestamp() * 1000)
    all_data = []
    while start_ms < end_ms:
        params = {'symbol': symbol, 'interval': interval, 'startTime': start_ms, 'limit': 1500}
        res = requests.get(url, params=params).json()
        if not res or isinstance(res, dict):
            break
        all_data.extend(res)
        start_ms = res[-1][0] + 1
    df = pd.DataFrame(all_data, columns=[
        'open_time', 'open', 'high', 'low', 'close', 'volume',
        'close_time', 'qav', 'trades', 'taker_base', 'taker_quote', 'ignore'
    ])
    df['open_time'] = pd.to_datetime(df['open_time'], unit='ms')
    for col in ['open', 'high', 'low', 'close', 'volume']:
        df[col] = df[col].astype(float)
    df.drop_duplicates(subset=['open_time'], inplace=True)
    df.set_index('open_time', inplace=True)
    return df

def prepare_indicators(df_1h, df_4h):
    df_4h['ema20_4h'] = df_4h['close'].ewm(span=20, adjust=False).mean()
    df_4h['ema50_4h'] = df_4h['close'].ewm(span=50, adjust=False).mean()
    df_1h['ema50'] = df_1h['close'].ewm(span=50, adjust=False).mean()
    df_1h['vol_ma20'] = df_1h['volume'].rolling(20).mean()
    high_low = df_1h['high'] - df_1h['low']
    high_close = (df_1h['high'] - df_1h['close'].shift()).abs()
    low_close = (df_1h['low'] - df_1h['close'].shift()).abs()
    tr = pd.concat([high_low, high_close, low_close], axis=1).max(axis=1)
    df_1h['atr'] = tr.rolling(14).mean()
    df_4h_shifted = df_4h[['ema20_4h', 'ema50_4h']].shift(1)
    merged = df_1h.join(df_4h_shifted, how='left')
    merged[['ema20_4h', 'ema50_4h']] = merged[['ema20_4h', 'ema50_4h']].ffill()
    cutoff = merged.index.max() - timedelta(days=DAYS)
    return merged[merged.index >= cutoff].copy()

data_map = {}
for sym in SYMBOLS:
    d1 = fetch_klines(sym, '1h', DAYS)
    d4 = fetch_klines(sym, '4h', DAYS)
    data_map[sym] = prepare_indicators(d1, d4)

all_timestamps = sorted(list(set().union(*(df.index for df in data_map.values()))))
balance = INITIAL_BALANCE
peak_balance = INITIAL_BALANCE
max_dd = 0.0
active_positions = []
closed_trades = []

for ts in all_timestamps:
    remaining_positions = []
    for pos in active_positions:
        sym = pos['symbol']
        if ts not in data_map[sym].index:
            remaining_positions.append(pos)
            continue
        row = data_map[sym].loc[ts]
        closed = False
        pnl_r = 0.0
        if pos['side'] == 'LONG':
            if row['low'] <= pos['sl']:
                pnl_r, closed = -1.0, True
            elif row['high'] >= pos['tp']:
                pnl_r, closed = 2.5, True
        else:
            if row['high'] >= pos['sl']:
                pnl_r, closed = -1.0, True
            elif row['low'] <= pos['tp']:
                pnl_r, closed = 2.5, True
        if closed:
            sl_pct = abs(pos['entry'] - pos['sl']) / pos['entry']
            fee_r = (TAKER_FEE + (MAKER_FEE if pnl_r > 0 else TAKER_FEE)) / sl_pct
            net_pnl_usd = pos['risk_usd'] * (pnl_r - fee_r)
            balance += net_pnl_usd
            peak_balance = max(peak_balance, balance)
            dd = (peak_balance - balance) / peak_balance * 100
            max_dd = max(max_dd, dd)
            closed_trades.append({
                'exit_time': ts, 'month': ts.strftime('%Y-%m'),
                'symbol': sym, 'side': pos['side'],
                'net_pnl_usd': net_pnl_usd, 'win': net_pnl_usd > 0
            })
        else:
            remaining_positions.append(pos)
    active_positions = remaining_positions
    if len(active_positions) < MAX_CONCURRENT_POS:
        held_symbols = {p['symbol'] for p in active_positions}
        for sym in SYMBOLS:
            if sym in held_symbols or len(active_positions) >= MAX_CONCURRENT_POS:
                continue
            if ts not in data_map[sym].index:
                continue
            row = data_map[sym].loc[ts]
            if pd.isna(row['atr']) or pd.isna(row['ema20_4h']) or pd.isna(row['vol_ma20']):
                continue
            long_cond = (row['ema20_4h'] > row['ema50_4h']) and (row['low'] <= row['ema50']) and (row['close'] > row['ema50']) and (row['close'] > row['open']) and (row['volume'] >= row['vol_ma20'])
            short_cond = (row['ema20_4h'] < row['ema50_4h']) and (row['high'] >= row['ema50']) and (row['close'] < row['ema50']) and (row['close'] < row['open']) and (row['volume'] >= row['vol_ma20'])
            if long_cond or short_cond:
                side = 'LONG' if long_cond else 'SHORT'
                entry, atr = row['close'], row['atr']
                sl = entry - 1.5 * atr if side == 'LONG' else entry + 1.5 * atr
                tp = entry + 2.5 * (1.5 * atr) if side == 'LONG' else entry - 2.5 * (1.5 * atr)
                active_positions.append({'symbol': sym, 'side': side, 'entry': entry, 'sl': sl, 'tp': tp, 'risk_usd': balance * RISK_PER_TRADE})
