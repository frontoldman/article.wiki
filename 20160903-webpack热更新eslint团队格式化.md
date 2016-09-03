之前一直没有研究清楚的webpack热更新技术，今天在小兄弟的推动下又去研究了一把，搞定

大致过程就是

入口添加下面两个文件，添加热更新插件，在首页添加hot更新

 entry: [
    './index.js',
    'webpack-dev-server/client?http://localhost:8080',
    'webpack/hot/only-dev-server',
  ]

plugins: [
    new webpack.DefinePlugin({
      'process.env.NODE_ENV': '"dev"'
    }),
    new webpack.HotModuleReplacementPlugin()
  ]

if (module.hot) {
  module.hot.accept()
}

搞定，实时刷新

然后搞了eslint格式化，这个配置比较简单，按照格式配置就好啦

 eslint: {
    formatter: require('eslint-friendly-formatter')
  },

 preLoaders: [
      {
        test: /\.vue$/,
        loader: 'eslint',
        exclude: /node_modules|assets/
      },
      {
        test: /\.js$/,
        loader: 'eslint',
        exclude: /node_modules|assets/
      }
    ],

然后有很多报错不规范的信息，改了一天，还是不放心merge到主分支上去，放弃