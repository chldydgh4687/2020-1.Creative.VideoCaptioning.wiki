### Abstract
- 해당 논문은 Video to Text 로 video description 혹은 video-captioning 이라는 기술의 명칭으로 불린다. 데이터셋으로는 과적합을 피하기 위한 다양성을 통하여, 유트브 영상에 대한 (MSVD)데이터셋등등으로 구성되어있다.   
- 위 논문의 기술의 데이터셋은 미리 뽑아져있는 단어와 자막을 text파일로 포맷팅하여, 'vid154':'youtube_id_초1_초2' 로 이루어진 Url 파일과 'vid154' : ['자막1','자막2'....] 로 이루어진 정답이 주어진 text 파일이 있다. 
- 위처럼 이루어진 train_text 파일을 통하여, 초1,초2 의 ffmpeg 의 portion of video 를 통하여 부분을 다운받아서 Extract_Feature.py 의 VGG16모델을 통하여, 각 프레임의 feature들을 .npy 벡터로 저장한다.
- 트레이닝과 테스트 방식은 뽑아낸 Feature 들은 RNN 인 TOP LSTM LAYER을 통하여 Video frame sequence의 역할로 비디오 프레임에 해당하는 feature들을 the next layer에서의 <pad>의해서 hidden representation 를 통해 영상 프레임을 잇는다. 3.1.(2) 위 과정이 끝날 경우 ( 프레임이 없는 경우 ), <BOS>란 시작 태그가 주어지며, 인코딩에서 했던 사슬을 PARAMETER θ(세타) 식과 (5)에 해당하는 softmax 함수에 의하여, <EOS> 가 토큰을 받을 때까지 벡터에 해당하는 단어를 병합한다. (decoding_stage)    
---  
### S2VT Architecture
![](https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/Arch_S2VT.png)
![](https://github.com/chldydgh4687/LinuxGuide/blob/master/wiki/S2VT/S2VT.png?raw=true)
---
### Paper : [https://vsubhashini.github.io/s2vt.html](https://vsubhashini.github.io/s2vt.html)
### Paper_git : [https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt](https://github.com/vsubhashini/caffe/tree/recurrent/examples/s2vt)
### Paper_home : [https://vsubhashini.github.io/s2vt.html](https://vsubhashini.github.io/s2vt.html)

---

### How to use Technology of the Paper 
1. caffe-py27-cu80 도커 리눅스 서버 버전을 run 하기.
2. 깃 작업공간 하나를 만드는 것을 추천합니다.
```
$cd /usr/lcoal/
$mkdir git
$cd git
```
3. Paper_git 구버전 caffe의 브런치를 clone 한다
```
git clone -b recurrent --single-branch https://github.com/vsubhashini/caffe.git
```
4. s2vt풀더로 이동
```
$cd /usr/local/git/caffe/examples/s2vt
```
5. vgg모델, 프레임feature.txt, vocabulary 다운로드
```
$./get_s2vt.sh 
$./download_data.sh
```
※ 완벽히 다운로드가 안되서 오류가 날 경우, 수동으로 paper_home 링크에서 [MSVD Data: Pre-processed MSVD Video Data](https://www.dropbox.com/sh/whatkfg5mr4dr63/AACKCO3LwSsHK4_GOmHn4oyYa?dl=0) 의 파일을 모두 받는다. 혹은 위의 소스코드에서 해당 파일을 다운받는 코드를 터미널에서 실행시킨다.
  
- 위의 다운로드를 완벽히 했을 경우, data풀더
![https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/data.png](https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/data.png)  

5. 미리 뽑혀진 feature들을 caffe network 입력에 넣을 hdf5로 변환한다. 그 전에 이 후에 protxt에 정의된 내용에 따라 network를 train을 하는데 frame7_stream_text_to_hdf5_data.py 와 맞지 않는 부분이 있어서 수정해줘야한다. vi 사용법은 생략합니다.
```
$vi frame7_stream_text_to_hdf5_data.py
```
- 이부분의 buffersize가 16으로 되어있는데 위의 #을 없애고 16에 해당하는 부분을 #을 붙혀 32를 활성화시킨다.
![https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/framemodified.png](https://raw.githubusercontent.com/chldydgh4687/LinuxGuide/master/wiki/S2VT/framemodified.png)  
- 16으로 둘 경우, s2vt.prototxt 의 hdf5_data_param 부분을 수정해준다.
```
name: "s2vt"
layer {
  name: "data"
  type: "HDF5Data"
  top: "cont_sentence"
  top: "input_sentence"
  top: "target_sentence"
  top: "stage_indicator"
  top: "frame_fc7"
  include { phase: TRAIN }
  hdf5_data_param {
    source: "./hdf5/buffer_16_s2vt_80/train_batches/hdf5_chunk_list.txt"
    batch_size: 80
  }
}
layer {
  name: "data"
  type: "HDF5Data"
  top: "cont_sentence"
  top: "input_sentence"
  top: "target_sentence"
  top: "stage_indicator"
  top: "frame_fc7"
  include {
    phase: TEST
    stage: "test-on-train"
  }
  hdf5_data_param {
    source: "./hdf5/buffer_16_s2vt_80/train_batches/hdf5_chunk_list.txt"
    batch_size: 80
  }
}bottom: "stage_indicator"
layer {
  name: "data"
  type: "HDF5Data"
  top: "cont_sentence"
  top: "input_sentence"
  top: "target_sentence"
  top: "stage_indicator"
  top: "frame_fc7"
  include {
    phase: TEST
    stage: "test-on-val"
  }
  hdf5_data_param {
    source: "./hdf5/buffer_16_s2vt_80/valid_batches/hdf5_chunk_list.txt"
    batch_size: 80
  }
}
layer {
  name: "reshape_stg_indicator" # from 80 32 to 80 32 1 to concat
  type: "Reshape"
  bottom: "stage_indicator"
  top: "stage_indicator_3axis"
  reshape_param {
    shape {
      dim: 80
      dim: 16
      dim: 1
    }
  }
}
```
6. s2vt풀더에 video 순서가 저장될 공간인 풀더를 다음과 똑같이 생성한다. 5번의 파일을 python으로 바로 실행할 경우 오류가 납니다.
```
$mkdir rawcorpus
$cd rawcorpus
$mkdir train
$mkdir test
$mkdir val
```
7. framefc7_stream_text_to_hdf5_data.py 실행
```
$python framefc7_stream_text_to_hdf5_data.py 
```

8. caffe는 해당 s2vt풀더에서 다음과 같은 명령어로 학습을 시킨다. 
```
$~(caffe를 설치한 경로)/build/tools/caffe train --solver ./s2vt_solver.prototxt
$/usr/local/bin/caffe train --solver ./s2vt_solver.prototxt
```

10. TEST 는 Run the captioner에 써져있는 것처럼

- val 데이터에 대한 예측을 진행
```
$python s2vt_captioner.py -m s2vt_vgg_rgb
```
- test 데이터에 대한 예측을 진행
```
$python s2vt_captioner.py -m s2vt_vgg_rgb -t
```

11. 결과 .txt는 /results/test.s2vt_vgg_rgb_beam_size_1.txt 으로 파일이 생성된다.
```
(일부 내용)
beam_size_1	vid1781	A small bear is walking on the ground.
beam_size_1	vid1921	A man is talking on the road.
beam_size_1	vid1750	The boys are playing.
beam_size_1	vid1528	A man is playing a guitar.
beam_size_1	vid1529	A man is talking on a street.
beam_size_1	vid1522	A man is taking a long board.
beam_size_1	vid1523	A man is riding a bicycle.
beam_size_1	vid1520	A man is playing with a room.
beam_size_1	vid1521	A man is playing with his hands.
beam_size_1	vid1526	A man is playing.
beam_size_1	vid1527	A man is playing a guitar.
beam_size_1	vid1524	A man is playing a guitar.
beam_size_1	vid1525	A small bear is sitting on the floor.
beam_size_1	vid1319	A man is running.
beam_size_1	vid1318	A man is sitting on a street.
beam_size_1	vid1311	A cat is playing with a toy.
beam_size_1	vid1310	A dog is eating.
beam_size_1	vid1313	The people are dancing.
beam_size_1	vid1312	A band is performing on a stage.
beam_size_1	vid1315	The man is doing the something.
beam_size_1	vid1314	A line of a race race.
beam_size_1	vid1317	A man is exercising.
beam_size_1	vid1316	A man is playing a card with his hand.
beam_size_1	vid1510	A woman is cracking open eggs.
beam_size_1	vid1416	A cat is sitting on the floor.
beam_size_1	vid1417	A man is taking a bath.
beam_size_1	vid1414	A man is chasing a man.
beam_size_1	vid1415	A man is driving a car on his front side of a car.
beam_size_1	vid1412	A man is playing with the house.
```
---
### coco-evaluation 평가 방법
0. 필요한 요구조건을 설치한다.
```
$apt-get install default-jdk
```
1. [https://github.com/tylin/coco-caption](https://github.com/tylin/coco-caption) 에서 clone을 다운받아 s2vt풀더에 붙여넣는다.
2. coco-caption 풀더로 가서 unzip을 다운받고 SPICE 점수를 실행하기위해서 ./get_stanford_models.sh 를 실행
```
$apt-get install unzip
$./get_stanford_models.sh
```
3. [https://github.com/vsubhashini/caption-eval](https://github.com/vsubhashini/caption-eval)에서 clone을 다운받아 s2vt풀더에 create_json_references.py 과 run_evaluation.py를 붙여넣는다.
4. test를 평가하고 싶다면 다음과 같은 명령어로 test 정답 문장을 json 파일로 변환시킨다.
```
$python create_json_references.py -i data/sents_test_lc_nopunc.txt -o data/sents_test_lc_nopunc.json
```
5. 다음과 같은 명령어로 예측한 test 문장이 얼마나 test 정답과 유사한지 coco 점수 항목으로 평가된다.
```
$python run_evaluations.py -i results/test.s2vt_vgg_rgb_beam_size_1.txt -r data/sents_test_lc_nopunc.json
```
6. 그래도 SPICE에서 문제가 발생할 경우 
- coco-caption 풀더에서 eval.py 에 spice 평가를 하는 부분을 없앤다. 
```
# =================================================
        # Set up scorers
        # =================================================
        print 'setting up scorers...'
        scorers = [
            (Bleu(4), ["Bleu_1", "Bleu_2", "Bleu_3", "Bleu_4"]),
            (Meteor(),"METEOR"),
            (Rouge(), "ROUGE_L"),
            (Cider(), "CIDEr"),
        ]  # type: List[Union[Tuple[Bleu, List[str]], Tuple[Meteor, str], Tuple[Rouge, str], Tuple[Cider, str]]]
```
- 본인은 spice.py 의 88번재 줄에서 keyError 라 나서 try: 오류구문 except: pass 를 이용했다.
--- 
# 논문의 코드가 안됬었을 때, 시도했던 다른 분의 코드

### Reference : [https://github.com/vijayvee/video-captioning](https://github.com/vijayvee/video-captioning)

### How to Demo (해당 논문을 시현해보기 위해서 위 링크를 참조하였다.)
1. Install all the packages mentioned in the 'Requirements' section for the smooth running of this project.
2. Using [Vid2Url_Full.txt](text_files/Vid2Url_Full.txt), download the dataset clips from Youtube and store in <YOUTUBE_CLIPS_DIR>.
   * Example to use Vid2Url - {'vid1547': 'm1NR0uNNs5Y_104_110'}
   * YouTube video identifier - m1NR0uNNs5Y  
   * Start time - 104 seconds, End time - 110 seconds
   * Download frames between 104 seconds and 110 seconds in https://www.youtube.com/watch?v=m1NR0uNNs5Y
   * Relevant frames for video id 'vid1547' have been downloaded
(다운로드를 받고 해당 repo의 이슈를 통하여 구간 영상을 나누고 해당 youtube영상의 위치로 보내주었다.)
3. Pass downloaded video paths and batch size (depending on hardware constraints) to extract_feats() in [Extract_Feats.py](Extract_Feats.py) to extract VGG16 features for the downloaded video clips and store in <VIDEO_DIR>.
(해당 경로에서 youtube영상의 위치로 잘 들어가는지 확인해주어야한다.)

4. Change paths in lines 13 to 16 in [utils.py](utils.py) to point to directories in your workspace.
(위의 한 영상의 demo를 돌릴 경우 13 to 16 줄 말고도 함수내에서 text 전체 영상이 아닌 한 영상의 id만 주면 된다.)

5. Run [training_vidcap.py](training_vidcap.py) with the number of epochs as a command line argument. eg. python training_vidcap.py 10

6. Pass saved checkpoint files from Step 5 to [test_videocap.py](test_videocap.py) to run trained model on the validation set. (위와 똑같이 python training vidcap.py 14 로 진행하면된다.)  

---

