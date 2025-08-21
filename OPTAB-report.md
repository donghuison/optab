# OPTAB 코드베이스 상세 분석 보고서

## 1. 프로젝트 개요

OPTAB은 **천체물리학 복사 유체역학 시뮬레이션**을 위한 **이상 기체 불투명도 테이블 생성 도구**입니다. 이 프로젝트는 일본 JAMSTEC의 Shigenobu Hirose가 개발했으며, 화학 평형 상태의 물질 조성으로부터 정확한 불투명도(opacity)를 계산합니다.

### 주요 특징
- 복사 유체역학 시뮬레이션의 핵심 구성 요소
- 화학 평형 조성과 일치하는 불투명도 테이블 생성
- 평균 및 단색 불투명도 계산 지원
- Fortran90 기반의 고성능 과학 계산 패키지

## 2. 핵심 기능

### 2.1 불투명도 계산 유형
- **Rosseland 평균 불투명도**: 복사 에너지 수송 계산용
- **Planck 평균 불투명도**: 복사 에너지 방출 계산용
- **Two-temperature Planck mean**: 복사 온도가 물질 온도와 다른 경우
- **단색 불투명도**: 특정 파장에서의 상세 불투명도

### 2.2 물리적 과정

#### 선 흡수 (Line Absorption)
- **원자 선**
  - Kurucz 데이터베이스 (gfall, gfpred)
  - Phoenix 원자 선 데이터
- **분자 선**
  - HITRAN: 표준 분자 분광 데이터베이스
  - HITEMP: 고온 분자 데이터
  - Exomol: 확장 분자 선 데이터 (매우 큰 데이터셋)

#### 연속 흡수 (Continuum Absorption)
- **제동복사 (Bremsstrahlung)**
  - van Hoof et al. (2014): 양이온의 자유-자유 전이
  - John (1988): H⁻ 제동복사
  - John (1975): H₂⁻ 제동복사
  - 원자 이온 제동복사
- **광이온화 (Photoionization)**
  - Verner & Yakovlev (1995): 원자 광이온화 단면적
  - Mathisen 편집: 종합 광이온화 데이터
  - TOPbase: Opacity Project 데이터베이스
  - Ohmura & Ohmura (1960): H⁻ 광이온화
  - Yan et al. (2001): H₂ 광이온화
- **충돌 유도 흡수 (CIA)**: 실험적 기능

#### 산란 (Scattering)
- **Thomson 산란**: 자유 전자에 의한 산란
- **Rayleigh 산란**
  - Rohrmann & Rueda (2022): 수소 원자
  - Rohrmann (2017): 헬륨
  - Tarafdar & Vardya (1973): H₂ 분자

## 3. 시스템 아키텍처

### 3.1 디렉토리 구조

```
optab/
│
├── src/                    # 핵심 물리 계산 엔진
│   ├── main.F90           # 주 프로그램
│   ├── const_module.F90   # 물리 상수
│   ├── continuum_module.F90  # 연속 불투명도
│   ├── line_module.F90    # 선 불투명도
│   ├── mean_module.F90    # 평균 불투명도
│   ├── voigt_module.F90   # Voigt 프로파일
│   ├── mpi_module.F90     # MPI 병렬화
│   └── ...
│
├── database/              # 분광 데이터베이스 처리
│   ├── HITRAN/           # HITRAN/HITEMP 데이터
│   ├── Kurucz/           # Kurucz 원자선
│   ├── NIST/             # NIST 원자 데이터
│   ├── TOPbase/          # TOPbase 광이온화
│   ├── Exomol/           # Exomol 분자 데이터
│   └── src/              # 데이터베이스 변환 도구
│
├── eos/                   # 화학 평형 계산 인터페이스
│   ├── FastChem/         # FastChem 연동
│   ├── TEA/              # TEA 연동
│   ├── Phoenix/          # Phoenix 연동
│   └── src/              # EOS 변환 도구
│
├── sample/                # 실행 예제
│   ├── table/            # 테이블 생성 예제
│   ├── cross/            # 단면적 계산 예제
│   └── python/           # 시각화 스크립트
│
└── work/                  # 작업 디렉토리
    └── FastChem-lnk_interpolate_dev/
```

### 3.2 핵심 모듈 상세 설명

#### 물리 계산 모듈 (src/)

**const_module.F90**
- 기본 물리 상수: 볼츠만 상수, 플랑크 상수, 광속
- 원자 단위 변환 상수
- 전자 질량, Thomson 산란 단면적

**continuum_module.F90**
- `brems_atom_vanHoof_2014()`: van Hoof Gaunt factor 계산
- `brems_atom_ferland()`: Ferland 제동복사 모델
- `brems_hm_john_1988()`: H⁻ 제동복사
- `cross_photo_verner()`: Verner 광이온화 단면적
- `cross_rayleigh_*()`: Rayleigh 산란 단면적

**line_module.F90**
- `line_molec()`: 분자선 불투명도 계산
- `line_kurucz()`: Kurucz 원자선 처리
- `line_kurucz_p()`: Phoenix 원자선 처리
- HDF5 형식의 선 데이터 읽기
- Voigt/Gaussian 프로파일 적용

**mean_module.F90**
- `mean_opac()`: Rosseland/Planck 평균 계산
- `mean_opac_lambda()`: 파장 기반 평균
- 온도 의존 가중 함수 적용

**voigt_module.F90**
- Voigt 함수 H(a,v) 계산
- Humlicek (1982) 알고리즘 구현
- 도플러 및 압력 확장 통합

**mpi_module.F90**
- 4차원 영역 분해
- MPI 통신 패턴 최적화
- 부하 균형 관리

## 4. 병렬화 전략

### 4.1 4차원 MPI 영역 분해

```fortran
! 총 MPI 프로세스 수
총_프로세스 = kprc × lprc × mprc × jprc

kprc: 파수 그리드 병렬화 (실험적)
lprc: 선 루프 병렬화 (실험적)
mprc: 선 블록 읽기 병렬화 (실험적)
jprc: 대기층 병렬화 (주로 사용)
```

### 4.2 병렬화 특징
- **동적 부하 균형**: 작업량에 따른 프로세스 재분배
- **HDF5 병렬 I/O**: MPI-IO 기반 효율적 파일 처리
- **메모리 최적화**: 블록 단위 데이터 처리
- **확장성**: 수백 개 코어까지 선형 확장

## 5. 실행 워크플로우

### 5.1 사전 준비

#### 필수 요구사항
- GNU Fortran (gfortran) `-fallow-argument-mismatch` 플래그 지원
- Open MPI (`mpif90`)
- HDF5 라이브러리 (Fortran 바인딩 포함)
- Python 3 (데이터 처리 및 시각화)

#### 빌드 절차
```bash
# 1. 주 실행 파일 빌드
cd src/
make clean && make

# 2. EOS 변환 도구 빌드
cd eos/src/
make clean && make all

# 3. 데이터베이스 변환 도구 빌드
cd database/src/
make clean && make all
```

### 5.2 단계별 실행 과정

#### 1단계: 화학 조성 준비
```bash
# FastChem으로 화학 평형 계산
cd work/FastChem-lnk_interpolate_dev/
./prep_FastChem

# HDF5 형식으로 변환
cd ../../eos/src/
./convert_FastChem input.dat
# 출력: eos.h5
```

#### 2단계: 불투명도 데이터베이스 구축
```bash
# HITRAN/HITEMP 데이터 다운로드
cd database/HITRAN/
python3 get_hitran_meta.py
python3 get_hitemp_multi.py

# Kurucz 원자선 데이터
cd ../Kurucz/
bash get_kurucz_lines.sh
python3 get_kurucz_gfgam.py

# NIST 원자 데이터
cd ../NIST/
python3 get_nist_parallel.py

# HDF5로 변환
cd ../src/
./convert_lines_h5
./convert_nist_h5
```

#### 3단계: 불투명도 계산 실행
```bash
cd sample/
# table.sh 스크립트 편집 (경로 설정)
export EOS='/path/to/eos.h5'
export OPTAB='/path/to/optab'
export DATABASE='/path/to/database'

# 실행 (12 MPI 프로세스, 약 68분)
bash table.sh
```

#### 4단계: 결과 시각화
```python
# Rosseland 평균 불투명도
python3 python/opac.py table ross 150

# Planck 평균 불투명도
python3 python/opac.py table pla 150

# 단색 불투명도 (파수 인덱스 30)
python3 python/mono.py table 30
```

## 6. 설정 시스템

### 6.1 주 설정 파일 (fort.5)

```fortran
! NAMELIST 기반 설정
&switches
  line_molecules = 1           ! 분자선 계산
  line_kurucz_gfpred = 1      ! Kurucz gfpred 데이터
  line_kurucz_gfall = 1       ! Kurucz gfall 데이터
  rayleigh_scattering_h2 = 1 ! H2 Rayleigh 산란
  rayleigh_scattering_he = 1 ! He Rayleigh 산란
  rayleigh_scattering_h = 1  ! H Rayleigh 산란
  electron_scattering = 1    ! Thomson 산란
  cia = 0                   ! 충돌 유도 흡수 (실험적)
  photoion_h2 = 1           ! H2 광이온화
  photoion_verner = 1       ! Verner 광이온화
  photoion_h_minus = 1      ! H- 광이온화
  brems_h_minus = 1         ! H- 제동복사
  brems_h2_minus = 1        ! H2- 제동복사
  brems_atomicions = 1      ! 원자 이온 제동복사
/

&cutoffs
  cutoff0_voigt = 1d2    ! Voigt 프로파일 차단 [cm^-1]
  cutoff0_gauss = 3d0    ! Gaussian 프로파일 차단
  delta_crit = 1d-4      ! 약한 선 제거 기준
  delta_voigt = 1d0      ! Voigt 프로파일 채택 기준
/

&grid_log_const
  k_total = 100000       ! 그리드 점 총 개수
  grd_min = 1d0         ! 최소 파수 [cm^-1]
  grd_max = 9d9         ! 최대 파수 [cm^-1]
/

&mpi_decomp
  kprc = 1              ! 파수 프로세스
  lprc = 1              ! 선 루프 프로세스
  mprc = 1              ! 읽기 프로세스
  jprc = 12             ! 층 프로세스
/
```

### 6.2 분자종 선택 (species_id.dat)
- 281개 분자 동위원소 지원
- HITRAN, HITEMP, Exomol 데이터 소스 선택
- 우선순위 기반 데이터 소스 지정

## 7. 과학적 특징

### 7.1 정확도 향상 요소
- **Voigt 프로파일**: 도플러 및 압력 확장 정확 모델링
- **온도/압력 의존성**: 상태 방정식과 일치하는 계산
- **다중 동위원소**: 281개 분자종의 동위원소 효과 포함
- **최신 데이터베이스**: 지속적으로 업데이트되는 분광 데이터

### 7.2 성능 최적화
- **HDF5 병렬 I/O**: 대용량 데이터 효율적 처리
- **선 강도 필터링**: STRENGTH_CUTOFF 컴파일 옵션
- **적응형 그리드**: 파수 영역별 해상도 조정
- **메모리 관리**: 블록 단위 처리로 메모리 사용 최적화

### 7.3 계산 범위
- **온도**: 100 K ~ 10,000 K (확장 가능)
- **압력**: 10⁻⁸ bar ~ 10³ bar
- **파수**: 1 ~ 10⁹ cm⁻¹
- **화학종**: H, He, C, N, O, Na, Mg, Al, Si, S, K, Ca, Ti, V, Cr, Mn, Fe, Ni, Zn

## 8. 응용 분야

### 8.1 천체물리학 응용
- **항성 대기 모델링**
  - 주계열성, 거성, 백색왜성 대기
  - 온도/압력 구조 결정
  - 스펙트럼 합성

- **외계행성 대기**
  - Hot Jupiter 대기 특성
  - 투과 스펙트럼 모델링
  - 방출 스펙트럼 계산

- **초신성 시뮬레이션**
  - 고온 플라즈마 불투명도
  - 복사 수송 계산
  - 광도 곡선 예측

- **원시행성계 원반**
  - 먼지와 가스 복사 전달
  - 온도 구조 모델링
  - 화학 진화 추적

### 8.2 실험실 플라즈마
- 관성 핵융합 연구
- 고에너지 밀도 물리
- 실험실 천체물리학

## 9. 개발 가이드

### 9.1 새로운 불투명도 소스 추가
1. `continuum_module.F90` 또는 `line_module.F90` 수정
2. fort.5에 새 스위치 추가
3. 데이터베이스 변환 도구 작성
4. 테스트 및 검증

### 9.2 디버깅 및 최적화
```bash
# 디버그 모드 활성화
# Makefile에서 -fbounds-check 주석 해제
FFLAGS = -Wall -fbounds-check

# 특정 층 디버깅
jprc = 1  # fort.5에서 설정

# 성능 프로파일링
FFLAGS += -pg  # gprof 사용
```

### 9.3 메모리 관리
- 병렬화 설정에 따라 1.5GB 이상 필요
- jprc 조정으로 메모리 사용량 제어
- MPIO 플래그로 병렬 I/O 최적화

## 10. 프로젝트 메타데이터

### 저자 정보
- **개발자**: Shigenobu Hirose (JAMSTEC)
- **이메일**: shirose@jamstec.go.jp

### 참고 문헌
- Hirose, S., Hauschildt, P., Minoshima, T., Tomida, K., and Sano, T.
  - Astronomy and Astrophysics 659, A87 (2022)
  - DOI: https://doi.org/10.1051/0004-6361/202141076
  - arXiv: https://arxiv.org/abs/2112.05689

### 라이선스
- 오픈소스 프로젝트 (LICENSE 파일 참조)

## 11. 요약

OPTAB은 천체물리학 연구에서 복사 전달 계산의 핵심 요소인 불투명도를 정확하고 효율적으로 계산하는 전문적인 과학 계산 도구입니다. 최신 물리 모델과 분광 데이터베이스를 통합하여 광범위한 온도와 압력 조건에서 신뢰할 수 있는 불투명도 테이블을 생성합니다.

### 주요 장점
- ✅ 포괄적인 물리 과정 구현
- ✅ 최신 분광 데이터베이스 통합
- ✅ 효율적인 병렬 처리
- ✅ 화학 평형과 일치하는 계산
- ✅ 검증된 과학적 정확도
- ✅ 확장 가능한 모듈 구조

이 도구는 현대 천체물리학 연구에서 필수적인 복사 유체역학 시뮬레이션을 위한 핵심 인프라를 제공합니다.

---
*문서 작성일: 2025년 1월*  
*OPTAB 버전: 최신 (2022년 논문 기준)*