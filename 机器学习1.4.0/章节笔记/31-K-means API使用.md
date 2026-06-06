# K-means API使用

## 学习目标
- 掌握本节涉及的核心概念、命令、代码、流程和注意事项。
- 能复现材料中的关键示例，并解释每一步的作用。

## 完整知识点

kmeans = KMeans(n_clusters=3)

# n_clusters: 指定 K 的值

kmeans.fit(X) # 训练

kmeans.predict(X) # 预测

kmeans.fit_predict(X) # 训练并预测

示例代码：

import matplotlib.pyplot as plt

from sklearn.cluster import KMeans

from sklearn.datasets import make_blobs

plt.rcParams["font.sans-serif"] = ["KaiTi"]

plt.rcParams["axes.unicode_minus"] = False

# 使用 make_blobs 生成 3 个簇，每个簇 100 个点

X, y_true = make_blobs(n_samples=300, centers=3, cluster_std=2)

fig, ax = plt.subplots(2, figsize=(8, 8))

ax[0].scatter(X[:, 0], X[:, 1], s=50, c="gray", label="原始数据")

ax[0].set_title("原始数据")

ax[0].legend()

# 使用 K-Means 聚类

kmeans = KMeans(n_clusters=3)

kmeans.fit(X)

y_kmeans = kmeans.predict(X) # 预测每个点的簇标签

centers = kmeans.cluster_centers_ # 获取簇中心

ax[1].scatter(X[:, 0], X[:, 1], s=50, c=y_kmeans)

ax[1].scatter(centers[:, 0], centers[:, 1], s=200, c="red", marker="o", label="簇中心")

ax[1].set_title("K-means 聚类结果 (K=3)")

ax[1].legend()

plt.show()

## 复习检查
- 本节有哪些必须记住的术语、命令或代码模板？
- 哪些示例可以自己独立复现？
- 这些知识点在实际项目中解决什么问题？
