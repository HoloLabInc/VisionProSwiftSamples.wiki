本ページでは visionOS の更新に伴う情報を掲載しています。

更新日：2024/09/18

## visionOS 2

本リポジトリに格納されている Chapter 2〜9 のサンプルはそのまま visionOS 2 においてビルド可能です。

### Chapter 4 

- ドラッグ時の動作がおかしくなることを確認しており、現在調査中です。

### Chapter 8

- BGM が鳴らない問題を確認しており、現在調査中です。
  - 暫定策として、本文 322 ページ、ImmersiveView.swift の 104 行目にある
    ```swift
    audio.play()
    ```
    を次のように変更することで回避できる場合があります。
    ```swift
    // 若干のタイムラグを置いてから BGM の再生を開始する
    Task { @MainActor in
        try? await Task.sleep(nanoseconds: NSEC_PER_MSEC * 500)
        audio.play()
    }
    ```
