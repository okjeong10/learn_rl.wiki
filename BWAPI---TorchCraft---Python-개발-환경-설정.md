# 설치
* 테스트 환경
  * Ubuntu 16.04
  * wine 1.6.2
  * Broodwar 1.16.1
  * BWAPI 4.1.2
  * TorchCraft 1.0.2
  * python 2.7
  * torchcraft-py 0.0.1

## wine 및 vc2013 runtime 설치
* 참고 : [BWAPI on Linux](https://github.com/TorchCraft/TorchCraft/blob/master/docs/user/bwapi_on_linux.md)
```bash
sudo apt-get install wine
winetricks -q vcrun2013
```

## 스타크래프트 설치
* 와인으로 C:\StarCraft 경로에 성치후 1.16.1 로 업데이트
* 혹은, 윈도우의 설치본이나 포터블 버전을 ~/.wine/drive_c/StarCraft 에 복사한다
* 실행파일의 경로는 '~/.wine/drive_c/StarCraft/StarCraft.exe' 이어야 함
* 스타크래프트에 등록된 유저가 없을 경우 스타크래프트를 실행하여 Single play > Custom 모드 에서 유저 아이디를 추가한다
* 스타크래프트 맵 폴더 이름 변경 (torchcraft 의 설치 스크립트가 경로를 찾지 못함)
```bash
mv ~/.wine/drive_c/StarCraft/maps ~/.wine/drive_c/StarCraft/Maps
```

## BWAPI설치
* [BWAPI 4.1.2](https://github.com/bwapi/bwapi/releases) 실행파일을 내려받아 설치
```bash
wget https://github.com/bwapi/bwapi/releases/download/v4.1.2/BWAPI_412_Setup.exe
wine BWAPI_412_Setup.exe
```
* 전체설치를 선택
* 설치중 스타크래프트 경로를 물어보는 경우엔 `MyComputer` > `C:\StarCraft\StarCraft.exe` 를 마우스로 찾아서 설정해준다 (10번이상 반복 필요)
* 설치 경로는 `C:\Starcraft\BWAPI` 로 설정
* 약 5분정도의 설치 완료 후 기타 사항(ChaosLauncher 등)실행하지 않고 끝냄
* 생성된 폴더 확인
  * `~/.wine/drive_c/StarCraft/BWAPI/`
  * `~/.wine/drive_c/StarCraft/bwapi-data/`

## TorchCraft 설치
* [torchcraft 1.0.2](https://github.com/TorchCraft/TorchCraft)
* torchcraft 1.2.0은 torchcraft-py 에서 현재 지원하지 않음
```bash
git clone https://github.com/TorchCraft/TorchCraft.git
cd TorchCraft
git checkout 836b2  #this commit fixed quick_setup.sh
bash quick_setup.sh
```
* 참고로, torch 와 torchcraft client 는 따로 추가 설치할 필요 없음

## torchcraft-py 설치
* [torchcraft-py 0.0.1](https://github.com/deepcraft/torchcraft-py)
```bash
git clone https://github.com/deepcraft/torchcraft-py.git
cd torchcraft-py
pip install -e .
```

# 설치 후 테스트
## torchcraft 서버 실행
* dll 모드로 실행 (권장하는 방법)
```bash
cd ~/.wine/drive_c/StarCraft
wine bwheadless.exe -e ~/.wine/drive_c/StarCraft/StarCraft.exe -l ~/.wine/drive_c/StarCraft/bwapi-data/BWAPI.dll --headful
```
* exe 모드로 실행 (테스트 필요함)
```bash
cd ~/.wine/drive_c/StarCraft
wine BWEnv.exe
```
* 서버가 실행되면 스타크래프트의 윈도우 창이 뜨고 '응답없음' 상태 임

## torchcraft-py 클라이언트 실행
### 커맨드라인
```bash
cd torchcraft-py
python examples/attack_weakest.py --ip=localhost --port=11111

# if can not find torchcraft-py.proto module
PYTHONPATH=${pwd} python examples/attack_weakest.py --ip=localhost --port=11111
```
### Pycharm IDE
* File | Open... | torchcraft-py/ 폴더 선택
* 인터프리터 선택
  * File | Settings... | Project:torchcraft-py | Project Interpreter | 2.7.x 를 선택 후 Ok
* 예제 스크립트의 파라메터 설정
  * examples/attack_weakest.py 파일 우클릭 | Run 'attack_weakest' 실행
    * 스크립트 파라메터 설정이 없어 에러 발생함
  * Run | Edit Configurations... | Script Parameters 에 `--ip=localhost --port=11111` 입력 후 확인
* TorchCraft 서버가 실행된 상태에서 Shift+F10 으로 실행시키거나 Shift+F9 로 디버깅 가능함

## 기타
* 클라이언트가 실행되면 서버의 윈도우 창에 플레이 되는 화면을 볼 수 있음
* 실행 시 서버가 죽거나 매우 느릴 경우 torchcraft 의 버전이 맞는지 확인 필요함
* StarCraft/bwapi-data/bwapi.ini 에서 종족, 맵 등을 설정할 수 있음