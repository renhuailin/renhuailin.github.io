---
title:  在Mac上本地部署Paraformer
date: 2024-03-08T11:04:01+08:00
summary: 在Rust代码中经常可以看到在struct的上面会有#[derive(Clone, Debug)]这样的代码，本文会解释这段代码的作用及与derive宏配合使用的常见trait。
slug: rust-dervice-trait
draft: true
categories:
  - Rust
tags:
  - Rust
---
		

拉取镜像

```
$ docker pull \
  registry.cn-hangzhou.aliyuncs.com/funasr_repo/funasr:funasr-runtime-sdk-cpu-0.4.4

$ cd ~/workspaces/docker/container-data
$ mkdir -p ./funasr-runtime-resources/models

$ docker run -p 10095:10095 -it --privileged=true \
  -v $PWD/funasr-runtime-resources/models:/workspace/models \
  registry.cn-hangzhou.aliyuncs.com/funasr_repo/funasr:funasr-runtime-sdk-cpu-0.4.4

```

然后在容器里运行命令
```
$ cd FunASR/runtime

$ nohup bash run_server.sh \
  --download-model-dir /workspace/models \
  --vad-dir damo/speech_fsmn_vad_zh-cn-16k-common-onnx \
  --model-dir damo/speech_paraformer-large-vad-punc_asr_nat-zh-cn-16k-common-vocab8404-onnx  \
  --punc-dir damo/punc_ct-transformer_cn-en-common-vocab471067-large-onnx \
  --lm-dir damo/speech_ngram_lm_zh-cn-ai-wesp-fst \
  --itn-dir thuduj12/fst_itn_zh \
  --hotword /workspace/models/hotwords.txt > log.txt 2>&1 &
```


下载示例
```
$ python3 funasr_wss_client.py --host "127.0.0.1" --port 10095 --mode offline --audio_in "../audio/asr_example.wav"
```

默认给的示例虽然能调用，但是不是同步的。我根据官方的实现，自己修改了一个。