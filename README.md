# 3D 回転トーラス（Canvas 投影）

トーラス（パラメトリック u 50 × v 30 分割）の頂点を 3 軸回転行列（X/Y/Z オイラー角）で回転し、透視投影で Canvas 600×600 に描画。
ワイヤフレーム / 塗り（裏面カリング+ランバート簡易シェーディング+depth ソート）切替対応。
主半径 R・チューブ半径 r・X/Y/Z 回転速度・カメラ距離スライダ調整、requestAnimationFrame ループで連続回転。
一時停止 / リセット / PNG 書出（canvas.toDataURL）対応。描画モードは localStorage に保存。
外部 API なし、Tailwind CDN のみ、商標含まず、Canvas 2D のみで WebGL 不使用。
