``` vs
コードブロックがバグるので、ダミー。
```
# SuperMario64HD のRun Stateのソース解析

* 走り動作に関係するステート
* 他の規則通り、Stateへ遷移時の処理、Stateの更新処理、Stateから抜ける（他のStateに遷移する）ときの処理について３つのメソッドからなる。
  - Run_EnterState
  - Run_SuperUpdate
  - Run_ExitState
* このStateの中で、「走り」と「歩き」両方の動作を取り扱っている。

## ソースの解析

* SuperMario64HD\Assets\Mario64HD\Scripts\Mario\MarioMachineStates.cs

```

// Stateの更新処理
void Run_SuperUpdate()
{
  // スティックの入力が0でない場合
  if (input.Current.MoveInput != Vector3.zero)
  {
    // スティックからの入力方向が、キャラクタの向きと反対方向を向いていた場合。
    // 厳密にはには スティックからの入力方向 と キャラクタの向き の角度が、110°よりも大きかった場合。
    // なぜ、110°なのだろうか？
    if (Vector3.Angle(input.Current.MoveInput, lookDirection) > 110)
    {
      // キャラクタの移動速度が、一定値以上の場合は急ブレーキ状態に遷移してreturn。
      if (moveSpeed > runSpeed * 0.56f)
      {
        currentState = MarioStates.Stop;
        return;
      }
      // もし、キャラクタ移動速度が、0の場合は、キャラクタの向きをスティックの入力方向へセットする。
      else if (moveSpeed == 0)
      {
        lookDirection = input.Current.MoveInput;
      }
    }
    
    /* 走り動作によるキャラクタの物理パラメータの更新を実施（詳細後述） */
    
  }

  // スティックからの入力が0の場合。
  else
  {

    // 移動速度が一定速度以上であれば、急ブレーキState(StopState)に遷移してreturn。
    // - 急ブレーキStateに遷移するときのしきい値は、スティックの入力が有りのとき(0.56f)と0の時(0.66f)で差分が有ることに注意。
    //   この辺の考察は切返し動作の分析のところで書いている。
    if (moveSpeed > runSpeed * 0.66f)
    {
      currentState = MarioStates.Stop;
      return;
    }
    
    // 移動速度が一定速度以下の場合は待機状態に遷移してreturn。
    // 面白いのは、移動速度が完全に0になっていなくても、待機状態に遷移してしまうこと。
    //   → 待機状態の動作で、減速処理があると言うことか？（詳細後述）
    else
    {
      currentState = MarioStates.Idle;
      return;
    }
      
  }

  /*  アニメーション制御を実施 */

}



```

## 動作モデルの詳細について

スティックの入力方向へ移動、スティック入力の大きさ＝移動速度。

基本的には、
「速度を落とさずに旋回」
の考え方。
車を操縦するのに似ている。

* ハンドル＝旋回
* アクセル＝進行方向への加速

の２つのIFで操作するイメージ。

イメージとしては、
小人さんが、
スティックの入力方向に向くように、ハンドルを切り、
スティックの入力の大きさに応じた速度になるように、アクセルを踏む、
という感じか。


### 動作の更新に関するソースコード

```
// キャラクタ向きを、スティックの入力方向へ回転させる。（回転速度：turnSpeedで）
RotateLookDirection(input.Current.MoveInput, turnSpeed);

// キャラクタ速度の大きさの更新
float targetSpeed = isTakingFallDamage ? runSpeed * 0.3f : runSpeed; // ダメージ中であれば、最高速度が３割減。
float acceleration = targetSpeed * input.Current.MoveMagnitude >= moveSpeed ? SuperMath.BoundedInterpolation(new float[] { 1.3f, 3f, 6f }, new float[] { 16, 12, 8, 6 }, moveSpeed) : 16;
moveSpeed = Mathf.MoveTowards(moveSpeed, targetSpeed * input.Current.MoveMagnitude, acceleration * controller.deltaTime);


// 接地している地表に、「再マッピング」している。
Vector3 f = Vector3.Cross(controller.currentGround.Hit.normal, Vector3.Cross(lookDirection, Vector3.up));
moveDirection = Math3d.SetVectorLength(f, moveSpeed);
```

### moveSpeed（速度の大きさ）の算出処理に関して

終速度を`moveSpeed * (スティック入力の大きさ)`に近づくように、現在速度を`acceleration`で加速する。

ここで注意は、
終速度<現在速度 の場合は、減速する場合もあること。

`acceleration`の算出処理を読んでみると、
* 減速する場合（終速度<現在速度）は、`acceleration = 16`で固定。
* 加速する場合（終速度>現在速度）は。。。なんか複雑なことをやっている。  
現在のキャラクタ速度に合わせて減速の加速度を調整する、ということをしている。

`SuperMath.BoundedInterpolation`メソッドを使用して、
現在速度(`moveSpeed`)に対する加速度を以下の関数形で指定している。

![](Material/Run_org_1_calcAcceleration.png)

<!--
★↓考察間違ってる！増速するときに、段階加速が適用されるんだ！！！

傾向としては、
-  現在の速度が大きければ、なかなか減速しない
-  現在の速度が小さければ、速やかに減速する
というようになっている。

これは既知の物理モデル（少なくとも自分の知っている）に一致していないようにみえる。
例えば、
* 粘性抵抗が働く場合のモデル→減速度は、現在速度に比例するはず。  
（速度が大きいほど減速が早い。逆である。）
* 摩擦抵抗？→ 減速度は常に一定になるはず。

無理やり納得しようとするなら、
自分が走っている時を考えれば、
心理的には、
スピードが出ているときはその速度を保とうとして、
出てないときは直ぐに止まろうとする、、、かな？
-->

### 接地している地表への「再マッピング」について

* Vector3.up = **スティックの入力方向を計算した平面** の法線ﾍﾞｸﾄﾙ
* controller.currentGround.Hit.normal = キャラクタの接地している面の法線ﾍﾞｸﾄﾙ

だと思う。
とすれば、この式のやっていることは、
スティックの入力方向を計算した平面上
にある（※）キャラクタ向きﾍﾞｸﾄﾙを、スティックの入力方向を計算した平面の法線ﾍﾞｸﾄﾙで、
 キャラクタの接地している平面への投影を行っている。
（下記図参照）  
※ 前に RotateLookDirection で回転させているので、既に該当平面上にはないかもしれない。しかし
投影していることには変わりなし。

![](Material/Run_org_2_map_moveDirection.png)


### 待機状態に遷移後の、動作について

移動速度が0になる前に、待機状態で遷移するロジックになっているため、
待機状態でも減速処理がある。

前の自分の実装では、ここ相当の減速処理は、走り動作の中でやっていた。
なぜ、待機状態に切り出しているんだろう？そっちの方が都合がいいことが有るんだろうか？

#### 待機状態(idleState)での該当の動作記述

減速度=60.0で減速している。  
→ この値は、ブレーキ時(BreakState)の減速度と一緒。

* SuperMario64HD\Assets\Mario64HD\Scripts\Mario\MarioMachineStates.cs

```
void Idle_SuperUpdate()
{

	/* 省略 */

	// コントローラからの入力がある場合は、Run State に遷移。
	if (input.Current.MoveInput != Vector3.zero)
	{
		currentState = MarioStates.Run;
		return;
	}

	// コントローラの入力が0の場合
	else
	{
		// 加速度(減速度) = 60.0f で減速。方向は変化なし。
		moveSpeed = Mathf.MoveTowards(moveSpeed, 0, 60.0f * controller.deltaTime);
		moveDirection = Math3d.SetVectorLength(moveDirection, Mathf.Abs(moveSpeed));
	}

	/* 省略 */

}

```

## アニメーション制御について


ソースは消しているが、最後に、アニメーションの制御の処理が書いてある。

* スティックの入力の大きさによって、「走り」・「歩き」・「忍び足」の三種類どのアニメーションを再生するかを決めている。  
→ 面白いのは、現在のキャラクタの速度によらず、スティックの入力の大きさのみによって、どのアニメーションが再生されるかが決まってしまうこと。
例えば、停止しているときから、急にスティックをmaxに倒すと、速度が殆ど出ていないにもかかわらず、はじめから走りのアニメーションが再生されるということ。
* また、走っている速度に応じて、体の傾き加減を変えたり、進行方向に対して体をひねったり？などをボーンレベルの高度な制御しているようだ。これには驚いた。


# モーションの実装

## 新モーションの実装

(2018/01/19)  
走りモーションを、
スマブラのファルコンのモーションを参考に作り直したので、
これを実装した。

### 走りのモーションの「走る速さ」の算出

なぜこの値が必要なのか？  
→ キャラクタの移動速度に合わせて、自然に見えるように走りモーションの再生ピッチを調整している。
その再生ピッチの計算するため。

* ①全ての親ボーンを操作して、実際にｷｬﾗｸﾀを走らせてみて、適切な、走りの速度を割り出す。
  * 新モーション：28ﾌﾚｰﾑ目で、z軸：79.80移動
  * 旧モーション：28ﾌﾚｰﾑ目で、z軸：31.11移動
* ②旧走りモーションと新走りモーションの、全ての親ボーンの移動速度の比から、新走りモーションにとって適切な再生ピッチを計算  
同じ速度の場合、新モーションの再生ピッチは、旧モーションの再生ピッチの、31.11/79.80倍になる。

