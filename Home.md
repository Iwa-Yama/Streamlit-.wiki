### _0. 目次_
>1. はじめに  
>2. テキスト表示コンポーネント  
>3. データ表示コンポーネント
>4. 入力ウィジェット（インタラクティブコンポーネント）
>5. レイアウトコンポーネント
>6. ステータス表示コンポーネント

### _1. はじめに_

この資料では、Streamlit の基本的なコンポーネントを学びます。
Streamlit は、Python コードだけで簡単に Web アプリを構築できるフレームワークです。
以下のコマンドでインストールします。

>pip install streamlit


アプリを起動するには、次のように実行します。

>streamlit run app.py

### _2.  テキスト表示コンポーネント_

テキストを表示するためのコンポーネントです。タイトルや説明文、マークダウン形式の文章などを簡単に描画できます。

#### 主なウィジェット  

**① st.title()**

大きなタイトルを表示します。

>import streamlit as st
>
>st.title("Streamlit チュートリアルへようこそ！")

**② st.header() / st.subheader()**

セクションの見出しとして利用します。

>st.header("これはヘッダーです")  
st.subheader("これはサブヘッダーです")

**③ st.markdown()**

Markdown 形式のテキストを表示します。HTMLタグの一部も使用可能です。

>st.markdown("**太字** や *斜体*、[リンク](https://streamlit.io) も使えます。")

**④ st.write()**

テキストだけでなく、数値・DataFrame・図なども自動的に整形して出力します。

>st.write("Streamlitはとても便利です！")  
st.write(2025, "年の学習を始めましょう。")

### _3.  データ表示コンポーネント_

データフレームやグラフを表示するためのコンポーネントです。

#### 主なウィジェット 
**① st.dataframe()**

インタラクティブな表形式でデータを表示します。

>import pandas as pd
>
>data = pd.DataFrame({
    "名前": ["Alice", "Bob", "Charlie"],
    "年齢": [25, 30, 35]
})  
st.dataframe(data)

**② st.table()**

静的な表としてデータを表示します。

>st.table(data)

**③ st.metric()**

数値データの指標や変化量を表示します。

>st.metric(label="売上高", value="¥1,200,000", delta="+5%")

**④ st.line_chart() / st.bar_chart()**

グラフを簡単に描画します。

>import numpy as np
>
>chart_data = pd.DataFrame(
    np.random.randn(20, 3),
    columns=['A', 'B', 'C']
)  
st.line_chart(chart_data)  
st.bar_chart(chart_data)

### _4.  入力ウィジェット（インタラクティブコンポーネント）_

ユーザーからの入力を受け取るためのウィジェットです。

#### 主なウィジェット 
**① st.text_input()**

文字列を入力します。

>name = st.text_input("あなたの名前を入力してください")  
st.write(f"こんにちは、{name} さん！")

**② st.slider()**

数値や範囲をスライダーで指定します。

>age = st.slider("年齢を選択", 0, 100, 25)  
st.write("あなたの年齢:", age)

**③ st.selectbox()**

選択肢の中から一つを選びます。

>option = st.selectbox("好きな言語を選択してください", ["Python", "Java", "C++"])  
st.write("あなたが選んだ言語:", option)

**④ st.checkbox() / st.radio()**

チェックボックスやラジオボタンを利用して選択します。

>agree = st.checkbox("利用規約に同意する")  
if agree:
    st.write("ありがとうございます！")
>
gender = st.radio("性別を選択してください", ("男性", "女性", "その他"))  
st.write("選択した性別:", gender)

### _5.  レイアウトコンポーネント_

アプリの見た目や配置を調整するためのコンポーネントです。

#### 主なウィジェット 
**① st.sidebar**

サイドバーに要素を配置します。

>with st.sidebar:
    st.header("設定パネル")
    st.selectbox("テーマを選択", ["ライト", "ダーク"])

**② st.columns()**

横並びのレイアウトを作成します。

>col1, col2, col3 = st.columns(3)  
col1.write("左のカラム")  
col2.write("中央のカラム")  
col3.write("右のカラム")

**③ st.tabs()**

タブ形式で内容を切り替えます。

>tab1, tab2 = st.tabs(["グラフ", "テーブル"])  
with tab1:
    st.line_chart(chart_data)  
with tab2:
    st.dataframe(data)

**④ st.expander()**

折りたたみ式のコンテナを作成します。

>with st.expander("詳細を表示"):
    st.write("ここに詳細情報を記載します。")

### _6.  ステータス表示コンポーネント_

アプリの状態を示すためのコンポーネントです。

#### 主なウィジェット
**① st.progress()**

進行状況を表示します。

>import time
>
>progress_bar = st.progress(0)  
for i in range(100):  
    time.sleep(0.02)  
    progress_bar.progress(i + 1)

**② st.spinner()**

処理中を示すスピナーを表示します。

>with st.spinner('読み込み中です...'):
    time.sleep(2)  
st.success('完了しました！')

**③ st.error(), st.warning(), st.info(), st.success()**

メッセージを種類別に表示します。

>st.success("処理が正常に完了しました！")  
st.info("情報: 次のステップに進んでください。")  
st.warning("注意: データが保存されていません。")  
st.error("エラー: データの読み込みに失敗しました。")  

#### 説明は以上になります！