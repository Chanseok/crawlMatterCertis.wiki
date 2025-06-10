Welcome to the crawlMatterCertis wiki!

## 다운로드 및 설치
```
git clone https://github.com/Chanseok/crawlMatterCertis.git
npm install    # package들 설치하기 
npm run build # 빌드하기
npm run dev # 실행하기
```

### DB 가져오기
* 25-06-09까지 크롤링한 데이터를 /documents 폴더에 위치시켜두었습니다. 
* '로컬DB'탭의 엑셀가져오기 기능을 이용해서 엑셀 파일을 선택하시면 로컬DB로 가져올수있습니다. 

## 환경 - prerequisites 
* git
* (nvm &) node

### git 설치 (생략)
### nvm 설치 (node 설치 활용은 이게 편합니다)
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash 
export NVM_DIR="$HOME/.nvm"
source "$NVM_DIR/nvm.sh"
nvm --version
```

### node 설치
```
nvm install node      # 최신 안정 버전 설치
nvm use node          # 해당 버전 사용
nvm alias default node  # 기본 버전으로 설정
```


