
***

`状況`
通信環境下でTargetRenderTextureを使用しマテリアルを作成、CaptureComponentを使用してデフォルト値をそのテクスチャへ設定すると、
描画結果が入れ替わるバグが発生する。

***

`対処法`
二つ対処法がある。
1. CaptureComponentをもう一つ持たせるとなぜか一つ目のCaptureComponentの入れ替わりは解消される。
増やしたCaptureComponentの描画結果が入れ替わるようになり、その増やしたカメラを直したかったらさらにカメラを増やせば治る。
一番最後にあるカメラだけがバグる。生贄のカメラを用意すれば治る方法。謎すぎる(？？？)
2. デフォルト値をクリアして、BeginPlay等や生成時などの初期化時にBluePrintやC++で割り当てる方法。
この方法が正攻法。参考にしたURL　https://youtu.be/jyNtFxLUXIg?si=-0vTO7f-EpoB699e
何をしているかというと、IslocalyControlledで現在行っている処理がローカル環境下か(HostならHost、ClientならClientから処理が呼ばれているか)を判定して、
ローカル環境なら値を設定するようにするというもの。
この場合判定が済めばCaptureComponent　からSet Texture Targetを呼び出すだけ。
参考にした動画ではis Ownerなどもしているが、これは武器クラス越しに操作しているアクターを取得して、それをIslocalyControlledで判定しているため。
実際に組み込んだBluePrint
![Desktop Screenshot 2023 09 14 - 23 53 29 96](https://github.com/jec-ci-projectvr/Project_SIGMA/assets/116783428/cb2a1f86-bf4b-4b90-aef2-1e092efebd33)

***

`考察`
このバグは例えばFPS、TPSでスコープを作成する時などに多く発生しそうな特徴がある。
原因としては恐らくUEのバグであり、デフォルト値で割り振られた値のTargetTextureは一つなのに通信を行うと
同一のマテリアルが理論上各々で一つずつ計二つ以上生まれることになる。
UEはDefaultPawn等のPlayerControllerは通信環境下になった場合勝手にローカルのものとして処理するから勝手に処理してくれるだろうと思うが、このようなバグが発生する。