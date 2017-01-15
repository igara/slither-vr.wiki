# Neta1.視点でリンク・ボタン操作するためには

![](https://raw.githubusercontent.com/wiki/igara/slither-vr/image/neta1-1.png)

見えない線状のゲームオブジェクトをCameraオブジェクト下に配置

https://github.com/igara/slither-vr/blob/ef4c03f4b0009a5a2b5c6b407f05f62f26125554/Assets/Slither/Title/TitleSceneScript.cs
より``` RedirectedOnTriggerExit ```、``` RedirectedOnTriggerStay ```メソッドで見えない線状のオブジェクトとテキストの衝突を利用してイベントを行っている
