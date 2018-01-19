

<!--

OneDrive\ドキュメント\ブログ記事（自作ゲーム）\記事・動画作成\20170730_モーション作成\20180114_アニメーション制御機能の仕様整理

-->

```
dummy
```

# 目的

Animation再生系メソッドの仕様について。なんか、経緯も合って複雑になっているから、
癖がある仕様は忘れないように、残しておく。（またソーストレースしなくてもいいように。）


## モーションの同期的シフト機能の仕様

### 説明

「走り」⇔「歩き」のモーション間の切替えなど、位相を保ってアニメーション切替行うことができる。

```
void AnimationManager::setAnim( PlayerCharacterEntity::AnimationID, double AnimSwitchTime=0.0, bool StopPrvAnim=true, bool SyncToPrv=false ); 
```
で、`SyncToPrv` のフラグを立てることで使用できる。


![](Material/0_2_1_AnimationSync.png)


### 仕様

* シフトする２つのモーションの AnimUniqueInfo で、正しく「m_fUniquePlayPitch」と「m_fAnimInterval」が設定されている必要がある。
	- m_fUniquePlayPitch は、シフト後の固有再生ピッチになるので、CurとPrvの２つの位相を保つようにﾓｰｼｮﾝを再生できるように設定しろ、ということ。
* シフト先のモーションにおける再生開始点は、２つのモーションの開始定義位置(→m_fAnimStartTimeで設定している値)を考慮して、２つのモーションの再生時間(インターバル時間→m_fAnimIntervalで設定している値)の比からシフト元モーションの現在再生位置からシフト先モーションにマッピングされる。


## ﾓｰｼｮﾝ切り出し機能と、ﾓｰｼｮﾝ繰り返し再生機能の関係について

### 説明

`AnimUniqueInfo`の、

`m_bCutPartAnimation`で有効化する、ﾓｰｼｮﾝ切り出し機能と、
`m_bRepeatAnimation`で有効化する、ﾓｰｼｮﾝ繰り返し再生機能の関係について。

この設定条件によって、
`m_fAnimStartTime`、`m_fAnimEndTime` の意味が変わってきてしまうため注意。

### 仕様

1. m_bCutPartAnimation = false && m_bRepeatAnimation = true の場合
	* 再生範囲は、取り込んだvmdファイルの**全区間**になる。
	* 再生開始位置は、m_fAnimStartTimeで設定した位置になる。（はじめの一回だけ、その位置から再生される）
2. m_bCutPartAnimation = false && m_bRepeatAnimation = false の場合
	* 繰り返し再生されず、最後まで再生されたらその位置（終端点）でﾓｰｼｮﾝ停止する。
	* その他の動作仕様は、1.のケースと同じ。
3. m_bCutPartAnimation = true && m_bRepeatAnimation = false の場合
	* `m_fAnimStartTime`、`m_fAnimEndTime` で設定した区間のみ再生される。
	* 繰り返し再生されず、最後まで再生されたらその位置（終端点）でﾓｰｼｮﾝ停止する。
4. m_bCutPartAnimation = true && m_bRepeatAnimation = true の場合
	* **非許容！**

matlixで書いてあげたほうが親切だよ！！！




## ブレンド時間の定義について

```
void AnimationManager::setAnim( PlayerCharacterEntity::AnimationID, double AnimSwitchTime=0.0, bool StopPrvAnim=true, bool SyncToPrv=false ); 
```


で、AnimSwitchTime で設定されるブレンド時間の意味について。

**「実ゲーム時間」ではなく、「フレーム時間」が適用されるらしい。**

` AnimationManager::PlayMain( double TimeElaps, Vector3D Pos, Vector3D Head )`
の処理を読んでみると、m_PlayPitchをゲーム時間に適用した上で、(m_dAnimSwitchTimeから)ブレンド比率を計算している。
→ちょっとこの仕様(実装)はどうなの。。という思いはあるが、
