# global-food-news
获取食品行业新闻
# 配置 Git 用户信息（替换为你的信息）
git config --global user.name "2F-KY"
git config --global user.email "18012755582@163.com"

# 初始化并推送
git init
git add .
git commit -m "feat: 初始化食品资讯聚合站"

# 替换 YOUR_USERNAME 为你的 GitHub 用户名
git remote add origin https://github.com/2F-KY/food-news-aggregator.git
git branch -M main
git push -u origin main
