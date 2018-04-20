1. npm init -yes
2. npm i webapck webpack-dev-server --save-dev
3.安装配置babel
  安装babel-core核心模块和babel-loader  npm i babel-core babel-loader --save-dev
  安装ES6和React支持    npm i babel-preset-es2015 babel-preset-react --save-dev
  配置.babelrc  告诉babel,编译JS代码时要用这俩个预设presets编译
      `{
        "presets" : ["es2015", "react"]
       }`
4.安装配置ESLint
  npm i eslint eslint-loader --save-dev
  npm i eslint-plugin-import eslint-plugin-react eslint-plugin-jsx-ally --save-dev
  npm i eslint-config-airbnb --save-dev
  配置.eslintrc`{"extends" : "airbnb", "rules" : {"comma-dangle" : ["error", "nerver"]}}`
5.配置webpack.config.js   npm i html-webpack-plugin --save-dev
`var path = require('path');
var webpack = require('webpack');
var HtmlwebpackPlugin = require('html-webpack-plugin');

var ROOT_PATH = path.resolve(__dirname);
var BUILD_PATH = path.resolve(ROOT_PATH, 'build');
var APP_PATH = path.resolve(ROOT_PATH, 'app');
module.exports= {
  entry: {
    app: path.resolve(APP_PATH, 'app.jsx')
  },
  output: {
    path: BUILD_PATH,
    filename: 'bundle.js'
  },

  //enable dev source map
  devtool: 'eval-source-map',
  //enable dev server
  devServer: {
    historyApiFallback: true,
    hot: true,
    inline: true,
    progress: true
  },
  resolve: {
    extensions: ['', '.js', '.jsx'],
    root: APP_PATH
  },
  module: {
    preLoaders: [
      {
        test: /\.jsx?$/,
        loaders: ['eslint'],
        include: APP_PATH
      }
    ],
    loaders: [
      {
        test: /\.jsx?$/,
        loaders: ['babel'],
        include: APP_PATH
      }    ]
  },
  plugins: [
    new HtmlwebpackPlugin({
      title: 'My first react app'
    })
  ]
}
`
6.添加组件热加载功能
npm i babel-preset-react-hmre --save-dev
`{
  "presets": ["react", "es2015"],
  //在开发的时候才启用HMR和Catch Error
  "env": {
   "development": {
     "presets": ["react-hmre"]
   }
  }
}`
 