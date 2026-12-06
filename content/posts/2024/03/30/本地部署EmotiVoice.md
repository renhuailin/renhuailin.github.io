---
title: "本地部署EmotiVoice"
date: 2024-03-30T14:36:11+08:00
draft: true
---

```
pdm add torch==1.11.0 torchaudio

pdm add numpy numba scipy transformers==4.26.1 soundfile yacs g2p_en jieba pypinyin pypinyin_dict

pdm add altair==4.0
```


然后就可以运行demo了。

```
python inference_am_vocoder_joint.py \
--logdir prompt_tts_open_source_joint \
--config_folder config/joint \
--checkpoint g_00140000 \
--test_file data/inference/text
```

在尝试运行API时报错：
```
/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/urllib3/__init__.py:35: NotOpenSSLWarning: urllib3 v2 only supports OpenSSL 1.1.1+, currently the 'ssl' module is compiled with 'LibreSSL 2.8.3'. See: https://github.com/urllib3/urllib3/issues/3020
  warnings.warn(
Process SpawnProcess-1:
Traceback (most recent call last):
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/soundfile.py", line 267, in <module>
    _snd = _ffi.dlopen('sndfile')
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/cffi/api.py", line 150, in dlopen
    lib, function_cache = _make_ffi_library(self, name, flags)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/cffi/api.py", line 832, in _make_ffi_library
    backendlib = _load_backend_lib(backend, libname, flags)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/cffi/api.py", line 827, in _load_backend_lib
    raise OSError(msg)
OSError: ctypes.util.find_library() did not manage to locate a library called 'sndfile'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/multiprocessing/process.py", line 315, in _bootstrap
    self.run()
  File "/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/multiprocessing/process.py", line 108, in run
    self._target(*self._args, **self._kwargs)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/uvicorn/_subprocess.py", line 78, in subprocess_started
    target(sockets=sockets)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/uvicorn/server.py", line 65, in run
    return asyncio.run(self.serve(sockets=sockets))
  File "/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/asyncio/runners.py", line 44, in run
    return loop.run_until_complete(main)
  File "/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/asyncio/base_events.py", line 642, in run_until_complete
    return future.result()
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/uvicorn/server.py", line 69, in serve
    await self._serve(sockets)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/uvicorn/server.py", line 76, in _serve
    config.load()
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/uvicorn/config.py", line 433, in load
    self.loaded_app = import_from_string(self.app)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/uvicorn/importer.py", line 19, in import_from_string
    module = importlib.import_module(module_str)
  File "/Library/Developer/CommandLineTools/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9/importlib/__init__.py", line 127, in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
  File "<frozen importlib._bootstrap>", line 1030, in _gcd_import
  File "<frozen importlib._bootstrap>", line 1007, in _find_and_load
  File "<frozen importlib._bootstrap>", line 986, in _find_and_load_unlocked
  File "<frozen importlib._bootstrap>", line 680, in _load_unlocked
  File "<frozen importlib._bootstrap_external>", line 850, in exec_module
  File "<frozen importlib._bootstrap>", line 228, in _call_with_frames_removed
  File "/Users/harley/workspaces/llm/EmotiVoice/openaiapi.py", line 15, in <module>
    import soundfile as sf
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/soundfile.py", line 276, in <module>
    _snd = _ffi.dlopen(_os.path.join(
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/cffi/api.py", line 150, in dlopen
    lib, function_cache = _make_ffi_library(self, name, flags)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/cffi/api.py", line 832, in _make_ffi_library
    backendlib = _load_backend_lib(backend, libname, flags)
  File "/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/cffi/api.py", line 827, in _load_backend_lib
    raise OSError(msg)
OSError: cannot load library '/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/_soundfile_data/libsndfile.dylib': dlopen(/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/_soundfile_data/libsndfile.dylib, 0x0002): tried: '/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/_soundfile_data/libsndfile.dylib' (no such file), '/System/Volumes/Preboot/Cryptexes/OS/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/_soundfile_data/libsndfile.dylib' (no such file), '/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/_soundfile_data/libsndfile.dylib' (no such file).  Additionally, ctypes.util.find_library() did not manage to locate a library called '/Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/_soundfile_data/libsndfile.dylib'
```

看报错信息应该是找不到`libsndfile.dylib`这个库了。

Google后发现官方的issues里有提到这个问题，it's a bug.   解决方案是install  `libsndfile` via homebrew and move this file to  上面的路径

```
brew install libsndfile
```

https://github.com/bastibe/python-soundfile/issues/310


Homebrew which is the _de facto_ installer on MacOS uses `/opt/homebrew/lib` for the M1 architecture instead of the `/usr/local/lib` which was used in Intel Macs.
我的电脑是 M2 architecture, 所以应该是安装在`/opt/homebrew/lib`下了。
```
$ ll /opt/homebrew/lib/libsndfile.dylib
lrwxr-xr-x@ 1 harley  admin    47B Mar 14 19:19 /opt/homebrew/lib/libsndfile.dylib -> ../Cellar/libsndfile/1.2.2/lib/libsndfile.dylib
```
真正的文件应该是`/opt/homebrew/Cellar/libsndfile/1.2.2/lib/libsndfile.dylib`
查看这个文件，发现也是symbolic link.
```
$ ll /opt/homebrew/Cellar/libsndfile/1.2.2/lib/libsndfile.dylib
lrwxr-xr-x@ 1 harley  admin    18B Aug 13  2023 /opt/homebrew/Cellar/libsndfile/1.2.2/lib/libsndfile.dylib -> libsndfile.1.dylib
```

```
$ cp /opt/homebrew/Cellar/libsndfile/1.2.2/lib/libsndfile.1.dylib /Users/harley/workspaces/llm/EmotiVoice/.venv/lib/python3.9/site-packages/_soundfile_data/libsndfile.dylib
```


```
pdm add fastapi pydub uvicorn  pyrubberband
```

运行：
```
$ cd 
$ source .venv/bin/activate
$ uvicorn openaiapi:app --reload --port 6006
```

不过这个的/docs下虽然能调用成功，但是不能直接播放返回的音频。
