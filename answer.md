# 想定回答

- 筆者が想定した練習問題についての解答集です。

## ２章

1. 本文中では`tenure`の平均値の計算を求めていましたが、正しくは`number`でした。

````r
data("apartment", package = "data4kawata")

mean(apartment$number)
````

2.

````r
data("apartment", package = "data4kawata")

lm(price ~ tenure + reform, apartment)
````
3. 3 (どちらも問題)

- 1 (データの事例数が限られている)は推定問題, 2 (必要な変数が含まれていない)は識別問題, に分類されることが多いです。

## ３章

1.

````r
data("apartment", package = "data4kawata")

mean(apartment$tenure)
````

2.

|面|度数|
|:-----:|:----:|
|表|2|
|裏|1|

3.

$$
1\times \underbrace{\frac{(20+50)}{100}}_{1部屋事例の割合} + 2\times \underbrace{\frac{30}{100}}_{2部屋事例の割合} =1\times 0.7 + 2\times 0.3=1.3
$$

## ４章

1.


````r
data("apartment", package = "data4kawata")

estimatr::lm_robust(tenure ~ number, apartment)
````

2.

- 条件付き平均値の計算: 築年数5年の物件内の条件付き分布は

$$
1部屋の割合=\frac{20}{20+30}=0.4
$$

$$
2部屋の割合=\frac{30}{20+30}=0.6
$$

なので

|築年数|平均部屋数|
|:----:|:----:|
|0|1|
|5|$1\times 0.4+2\times 0.6=1.6$|

- 線型モデルの計算: 少し難しい問題です。ポイントは, 本問題の設定 ($X$ は２種類の値 (築年数$=0,5$) しかなく、モデルには２つのパラメタ ($\beta_0,\beta_1$) がある)では, 線型モデルは平均部屋数に完璧に当てはめることができることです。

- 築年数 $=0$ の場合, モデルは1を算出する必要がある

$$
\beta_0 + \underbrace{\beta_1\times 築年数}_{=0}=1
$$

- 築年数 $=5$ の場合, モデルは1.6を算出する必要がある

$$
\underbrace{\beta_0}_{=1} + \beta_1\times \underbrace{築年数}_{=5}=1.6
$$

よって $\beta_0=1$ および

$$
1 + \beta_1\times 5 = 1.6
$$

整理すると

$$
\beta_1=\frac{1.6-1}{5}=0.12
$$

3. 3 (どちらも正解)

- OLSが、元のYともYの条件つき平均値、どちらについても最も当てはめるモデルを算出するのは、本書を通じて重要な性質です。


## 5章

1.

````r
data("apartment", package = "data4kawata")

estimatr::lm_robust(tenure ~ price + number, apartment)
````

2. 2 (信頼区間の幅が0になる)

- 推定誤差は個人差が存在する (平均値と乖離した個人が存在する) 限りは、どれだけ事例数があっても、存在します

3. 3 (どちらも誤り)

- 1で計算した信頼区間は、「本当の値を100 $\%$ 含んでいる」、あるいは「100 $\%$ 含んでいない」、のどちらかです。「95 $\%$」は、**データを収集して信頼区間を計算する前の時点**において、「これから計算する信頼区間がパラメタを含む確率」です。

## 6章

1.

````r
data("apartment", package = "data4kawata")

estimatr::lm_robust(
  tenure ~ price*number + I(price^2) + I(number^2),
  apartment)
````

2. 推定されたモデルは, $E[tenure\mid price, number]$ に極力近似するが、誤定式である限り常に乖離が存在する。 条件付き母平均と完全一致するためには、以下を達成する$\beta$ が存在する必要がある

$$
E[tenure\mid price, number] = \beta_0+\beta_1\times price + \beta\times number
$$

3. `price`と`number`の交差項や高次項を極力加えた複雑なモデルを推定する。

## 7章

1.

````r
set.seed(111)

data("apartment", package = "data4kawata")

split <- rsample::initial_split(apartment, prop = 1 / 5)

train <- rsample::training(split)

test <- rsample::testing(split)

model <- lm(tenure ~ price + number, train)

predict <- predict(model, test)

mean((test$tenure - predict)^2)

````

2. 2 (パラメタの点推定値の推定誤差が0になる)

- これは事例が無限大に増えれば成り立つ性質です。「増えたとしても有限である」と想定するのであれば、3 (どちらでもない)が正答になります

3. 3 (パラメタについての推定誤差が生じ, 完璧な予測が不可能になる)

- ただし「事例数が無限大ある」と想定するのであれば、パラメタについての推定誤差は無くなります。しかし完璧な予測は依然として不可能なので、2 (完璧な予測が不可能になる)が正答になります。

## 8章

1. $X=0$ ならば, $D=1$　と $D=0$ のどちらの場合も $Y$ の平均値は4, $X=1$ の場合も, $D=1$ と $D=0$ ともに $Y$ の平均値は10なので、調整後の平均差は0

2. $D=0$ ならば $Y$ の単純平均は

$$
\frac{4+10}{2}=7
$$

$D=1$ ならば

$$
\frac{4+10+10}{3}=8
$$

よって $Y$ の平均値の単純差は $8-7=1$

3. $X=0$ と $X=1$ のどちらでも条件付き平均差は0なので、同質性の仮定を満たしている

## 9章

1. $Y_1-Y_0$ を全ての事例について計算するとそれぞれ, 2,0,1なので、平均効果はその平均値である

$$
\frac{2+0+1}{3}=1
$$

2. SUTVAと介入の独立性が満たされているのであれば、以下で十分である。

````r
data("apartment", package = "data4kawata")

estimatr::lm_robust(
  tenure ~ reform,
  apartment)
````

3. reform (改築) を行っても、tenure (築年数) は不変的であると考えられる。よってreformがtenureに与える因果効果は0であると考えられる。

- 2.の推定結果 (reform = 1と0の間で, tenureに明確な差がある)は、reformがランダムに決まっていない (あるいはSUTVAが成り立っていない)ことを示唆します。

## 10章

1.

````r
data("apartment", package = "data4kawata")

estimatr::lm_robust(
  price ~ reform + tenure + I(tenure^2),
  apartment)
````

2. `distance` (駅からの距離) は, `reform` (改装) によって変化しない変数であると考えられる。 また`price` (価格)にも `reform`にも影響を与えると考えられるので, $X$ に含めるべき

3. 「取引されたかどうか」を表す変数 `trade` を想定すると、apartmentデータでは、すべての事例について `trade = 1` であり, $X$ に実質的には加えられていると解釈できる。 `trade` は、`reform` の影響を受ける (改装されたかどうかで、取引されやすさが変化しうる) と考えられるので、介入の影響を受ける変数が $X$ に含めてしまっており、バッドコントロールとなっている。

## 11章

1. 最も直接的な方法は、パイロット的に実際に100円で売ってみて収集した販売データの活用である。ただしこのパイロット的な販売と通常販売で、消費者の購買行動が不変である、という仮定 (およびパイロット販売を行うための費用) が必要となる。

2. 理想的には、「ある求人の賃金をランダムに提示する」というRCTを行えば良い。次善の方法は、「提示賃金がランダムに変化している」という自然実験的な状況を見つけることである。

3. 同じ仕事内容内で, 高校卒と大学卒を比較すれば良いので, 以下を推定すれば良い

$$
E[賃金\mid 高校卒, 仕事内容] - E[賃金\mid 大学卒, 仕事内容]
$$

## 12章

1.

````r
data("apartment", package = "data4kawata")

model <- lm(
  tenure ~ price,
  apartment)

result <- car::Boot(model, R = 1000)

confint(result, type = "basic")
````

2. ブートストラップで計算した信頼区間と頑強な標準誤差から計算した信頼区間が十分に類似しているとすると, p値は0.05以下になっている。

3. 1で**すでに**計算した信頼区間は、「本当の値を100 $\%$ 含んでいる」、あるいは「100 $\%$ 含んでいない」、のどちらかである。「95 $\%$」は、**具体的にデータを収集して信頼区間を計算する前の時点**において、「これから計算する信頼区間がパラメタを含む確率」である。
