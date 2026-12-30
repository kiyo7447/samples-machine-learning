# 機械学習のサンプル集

Azure Machine Learningのチュートリアルと、Google Colaboratoryで使うPython入門のノートブックです。

## 構成

### Azure Machine Learning

[`AzureMachineLearningTutorials/`](./AzureMachineLearningTutorials) は、Microsoftのチュートリアルのノートブックです（英語）。

| フォルダー | 内容 |
|---|---|
| [`create-first-ml-experiment`](./AzureMachineLearningTutorials/create-first-ml-experiment) | 糖尿病のデータを使った回帰（Ridge回帰）で、学習の記録とモデルの取得を試す |
| [`image-classification-mnist-data`](./AzureMachineLearningTutorials/image-classification-mnist-data) | 手書き数字（MNIST）の画像分類。学習、Azure Container Instancesへの配置、暗号化したままの推論の3部構成 |
| [`regression-automl-nyc-taxi-data`](./AzureMachineLearningTutorials/regression-automl-nyc-taxi-data) | 自動機械学習（AutoML）で、ニューヨークのタクシー料金を予測する |
| [`machine-learning-pipelines-advanced`](./AzureMachineLearningTutorials/machine-learning-pipelines-advanced) | パイプラインを使って、画像をまとめて分類する |

各フォルダーの `.yml` に、必要なPythonのパッケージが書かれています。

### Google Colaboratory

| ファイル | 内容 |
|---|---|
| [`2-1_python_and_colab.ipynb`](./GoogleColaboratory/2-1_python_and_colab.ipynb) | Colaboratoryの使い方と、データ分析に使うPythonの基礎（日本語） |

## 使い方

- **Azure Machine Learning:** Azureのサブスクリプションとワークスペースが必要です。ワークスペースのノートブック環境にフォルダーごとアップロードし、ノートブックを上から順に実行します。
- **Google Colaboratory:** ノートブックをGoogle ドライブにアップロードし、Colaboratoryで開きます。

## 注意

- 2020年ごろに作られたもので、Azure MLの旧版のSDK（v1、`azureml-sdk`）とPython 3.6を使っています。現在の環境では、そのまま動かない可能性があります。
- コンピューティングやデプロイしたサービスには、Azureの料金がかかります。使い終わったら、ノートブックの最後にある手順で削除してください。

## 今後追加したいもの

- 分類、教師なし学習、強化学習
- 自然言語処理（形態素解析、感情分析、BERT）
- 画像認識、物体検出（SSD、YOLO）、敵対的生成ネットワーク（GAN）
- 時系列の予測（ARIMA、Prophet、ForecastTCN）
