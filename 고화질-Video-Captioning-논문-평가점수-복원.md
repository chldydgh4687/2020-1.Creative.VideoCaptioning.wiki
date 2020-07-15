## 주의해야할 점 
    
- vgg16과는 입력과 출력 shape이 다르기 때문에 caffe에서는 prototxt로 학습하려는 shape이 기술되있는데 inceptionv4에 맞게 바꿔줘야한다. 

## optimization Parameter condition

- features_batch to hdf5 : 32
- s2vt_batch : 80
- iter : 10000
- learning_rate : 원복과 맞추기위해 조정
- step_size : 원복과 맞추기위해 조정

---

## VGG16

- 논문의 점수
<img src="https://github.com/chldydgh4687/2020-1.VideoCaptioning/blob/master/pic/s2vt_paper_score.png" width="30%">

- 복원 점수
<img src="https://github.com/chldydgh4687/2020-1.VideoCaptioning/blob/master/pic/vgg_ext.png?" width="100%">



## InceptionV4

<img src="https://github.com/chldydgh4687/2020-1.VideoCaptioning/blob/master/pic/inv4_paper_score.png?raw=true" width="30%">

- 복원 점수
<img src="https://github.com/chldydgh4687/2020-1.VideoCaptioning/blob/master/pic/inv4_ext.png?raw=true?" width="100%">
