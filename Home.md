# 解析のコンセプト
アニメの女性キャラの公開されている身長、スリーサイズを使って

体型をクラスタリングしてみる。

# データソース
wikipediaに掲載されている2013春～2015春アニメ

その中でも女性のスリーサイズが公開されているアニメの女性キャラのみを利用した。

公開されていないものについては利用していない。

男の娘、双葉杏(デレマス陣で一人だけ非公開)は除いた。

# とてもおおまかな解析手順
主成分分析した後、k-meansでクラスタリングする。

# 解析手順
あとで書く。

データを読み込み、外れ値などをみるためにプロットをしてみる。

    # データの読み込みを行ったのち、双葉杏のデータを削除
    test_data <- read.csv("test_data.csv",header=T)
    three_size_data <- test_data[-5,]
    
    # 身長、各スリーサイズの関係をプロット
    plot(three_size_data[5:8])

![身長、各スリーサイズの散布図](wiki/images/plot_three_size_data.png)

ぱっと見る限りでもそれぞれに対して正の強い相関が見られる。

念のため相関行列も求めてみる。

    # ピアソンの積率相関係数で計算
    cor(three_size_data[5:8],method = "p")

|        |    height |      bust |     waist |      hips |
|-------:|----------:|----------:|----------:|----------:|
| height | 1.0000000 | 0.6755344 | 0.4835253 | 0.7053374 |
|   bust | 0.6755344 | 1.0000000 | 0.6129001 | 0.8339436 |
|  waist | 0.4835253 | 0.6129001 | 1.0000000 | 0.6531310 |
|   hips | 0.7053374 | 0.8339436 | 0.6531310 | 1.0000000 |

相関が高い場合、そのままクラスタリングしてはいけないため、主成分分析にかける。

    three_size_data.pca.base <- prcomp(three_size_data[5:8],scale = T)
    three_size_data.pca <- data.frame(three_size_data.pca.base$x)
    keys <- names(three_size_data.pca)

|   |         PC1 |         PC2 |         PC3 |         PC4 |
|--:|------------:|------------:|------------:|------------:|
| 1 | -0.84971998 |  0.61125049 |  0.08306871 |  0.50873332 |
| 2 | -2.14577340 |  2.66064276 | -0.25104666 |  0.09534991 |
| 3 |  0.81611920 |  0.61102283 |  0.06648601 | -0.03129495 |
| 4 |  0.68367180 |  0.02095281 | -0.79663940 | -0.31067659 |
| 6 |  0.08321841 | -0.58707720 |  0.77763771 | -0.07648983 |
| 7 |  1.03095032 |  0.08723054 | -0.42333539 |  0.10343599 |

このデータを使ってクラスタリングしてみる。

クラスタリングには[ykmeans](http://d.hatena.ne.jp/yokkuns/20140316/1394975943)を利用している。

クラスタの数については3～5を指定してみた。

    three_size_data.ykmeans <- ykmeans(three_size_data.pca,keys,"PC1",3:5)
    table(three_size_data.ykmeans$cluster)

|  1 |  2 |  3 |  4 |  5 |
|---:|---:|---:|---:|---:|
| 30 | 60 | 42 | 61 | 24 |

クラスタの数については5が採用された。
PC1とPC2についてどのようにクラスタリングされているか見てみる。

    ggplot(three_size_data.ykmeans,aes(x=PC1,y=PC2,col=as.factor(cluster),shape=as.factor(cluster))) + geom_point()

![PC1とPC2におけるクラスタリングの結果](wiki/images/plot_pca_cluster.png)

かなり綺麗に分かれている。

各クラスタごとの身長、各スリーサイズの平均値を求め、それをレーダーチャートにしてみる。

    three_size_data.means <- ddply(three_size_data,.(cluster),summarize,Avg_height=mean(height),Avg_bust=mean(bust),Avg_waist=mean(waist),Avg_hips=mean(hips))
    
    #レーダーチャート用の最大値、最小値を追加
    radar.maxmin <- data.frame(
      cluster=c('max','min'),
      Avg_height=c(170,140),
      Avg_bust=c(95,70),
      Avg_waist=c(60,50),
      Avg_hips=c(90,70)
    )
    
    three_size_data.radarchart <- rbind(radar.maxmin,three_size_data.means[2:5])
    radarchart(three_size_data.radarchart, axistype = 2,seg = 5, plty = 1:5, plwd = 4, pcol=rainbow(5))
    legend("topright", legend = 1:5, col = rainbow(5), lty = 1:5)

| cluster | Avg_height | Avg_bust | Avg_waist | Avg_hips |
|--------:|-----------:|---------:|----------:|---------:|
|       1 |   168.4300 | 94.90000 |  59.43333 | 89.83333 |
|       2 |   159.8183 | 85.85000 |  58.48333 | 85.41667 |
|       3 |   164.4881 | 82.85476 |  55.42857 | 83.09524 |
|       4 |   153.4361 | 78.65574 |  55.80328 | 80.44262 |
|       5 |   145.6458 | 70.95833 |  52.29167 | 72.91667 |

![各クラスタごとの身長、各スリーサイズの平均](wiki/images/plot_clustering_avg.png)

# 考察
それなりに上手くクラスタリングできてしまった。

# 参考文献
酒巻隆治,里洋平 (2014) 『ビジネス活用事例で学ぶデータサイエンス入門』 ソフトバンククリエイティブ.