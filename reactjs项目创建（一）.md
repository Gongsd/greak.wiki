1# .npm init****
2# .npm i webpack
3# .cnpm i babel-cli -g
4# .新建文件：.babelrc
5# .配置.babelrc文件内容
  {
    "presets" : ['es2015'],
    "plugins" : []
  }
6# .安装预设： cnpm i --save-dev babel-preset-es2015
7# .安装loader : cnpm i style-loader css-loader --save-dev
8# .新建文件：webapck.config.js
9# .配置webapck.config.js
var path = require('path');
module.exports = {
	entry: path.join(__dirname, 'index'),
	output: {
			path: __dirname,
			filename: 'bundle.js'
	},
	module: {
		loaders: [
			{
				test: /\.css$/,
				loaders: ['style', 'css']
			}
		]
	}
};
10# .安装html-webpack-plugin: cnpm i html-weback-plugin --save-dev
 配置html-webapck-plugin 
var path = require('path');
var HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
	entry: path.join(__dirname, 'index'),
	output: {
			path: __dirname,
			filename: 'bundle.js'
	},
	module: {
		loaders: [
			{
				test: /\.css$/,
				loaders: ['style', 'css']
			}
		]
	},
	plugins: [
		new HtmlWebpackPlugin({
			title: 'use plugin'
		})
	]
};
11# .实时构建
cnpm i webpack-dev-server -g

