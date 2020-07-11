### COCO 평가 코드 임포트

reference : https://github.com/vsubhashini/caption-eval , https://github.com/tylin/coco-caption
- coco-caption 평가 코드 클론 생성. s2vt 프로젝트에 임포트
- 코드분석
    - create_json 파이썬 파일을 이용하여 정답에 대한 문장들을 평가가 가능한 json 포맷팅으로 바꿔준다.
    - json 포맷팅에 대한 것을 run_evaluations.py를 이용하여 학습하고 테스트로 나온 예측 문장들이 있는 텍스트파일을 명령인수로 넣어준다.

BLUE, Meteor, Rouge-L, CIDEr 에 대한 점수를 뽑을 수 있다.

### 고화질 Video Captioning 논문 평가점수 복원(inception_v4)

- 주의해야할 점 
    - vgg16과는 입력과 출력 shape이 다르기 때문에 caffe에서는 prototxt로 학습하려는 shape이 기술되있는데 inceptionv4에 맞게 바꿔줘야한다. 

- 논문의 점수

- 복원 점수