# Endoscopy Lesion Real-time Segmentation

내시경 병변 실시간 분할 프로젝트. 누수 없는 멀티센터 데이터 파이프라인, 외부 센터(OOD) 일반화 검증, 내시경 특화 노이즈 대응, TensorRT 정밀도 사다리(FP32/FP16/INT8) 기반 실시간 추론을 다룬다.

> 진행 중인 프로젝트입니다. 이전 버전(v1): [Task_DE-ColonSegNet](https://github.com/HJ-LIM-DS/Task_DE-ColonSegNet)

## 환경 설정

```bash
cp .env.example .env   # WANDB_API_KEY 등 입력
```

## 데이터

공개 데이터셋(Kvasir-SEG, CVC-ClinicDB, ETIS-LaribPolypDB, BKAI-IGH NeoPolyp, PolypGen, SUN-SEG, Hyper-Kvasir, EDD2020, LDPolypVideo, COLON-BENCH)을 사용한다. 원본 데이터는 각 라이선스에 따라 이 저장소에 포함하지 않는다.
