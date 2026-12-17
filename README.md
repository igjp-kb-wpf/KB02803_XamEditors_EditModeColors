# XamEditors 編集時の文字色と背景色を設定する

XamEditors (XamCurrencyEditor、XamDateTimeEditor、XamMaskedEditor、XamNumericEditor など) の編集中の文字色と背景色を変更するサンプルです。
それぞれのエディターを対象にした `Style` を用意し、`IsInEditMode` が `True` のときの `Trigger` で `Background` と `Foreground` を設定しています。

詳しい解説は、KB 記事「[XamEditors 編集時の文字色と背景色を設定する](https://kb.jp.infragistics.com/?p=2803)」を参照してください。

## ポイント

- [MainWindow.xaml](KB2803_XamEditors_ForegroundBackgroundSetting/MainWindow.xaml): 各エディターの `Resources` に `Style` を置き、`Trigger Property="IsInEditMode" Value="True"` で編集中の色 (背景を赤、文字を白) を設定しています。

## 実行方法

Visual Studio でソリューション `KB2803_XamEditors_ForegroundBackgroundSetting.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 で、Infragistics WPF 19.2 のアセンブリ (`InfragisticsWPF4.*`) を参照します。作成時点の版のまま保存してあるため、実行には Infragistics WPF 19.2 のインストールが必要です。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
