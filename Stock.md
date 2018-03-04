# Stock_Base

## Stock_Base.jsonForcast(code)

```
code:6位股票代码
下载并返回json，存放在./data/forcast/目录
```

## Stock_Base.nprgForcast

如果存在3家以上机构预测，则返回预测结果（净利润年增长率）

```
code：6位股票代码
返回：净利润年增长率预测值
```

## Stock_Base.get_data(dataType, year, q=4)

数据不准，不建议使用
```
dataType：'profit', 'report', 'growth'：利润、年报、增长报表
返回：dataframe
```

## Stock_Base.price_df(date, code)

```
date：'2017-01-25'
code：6位股票代码
返回：dataframe, 从指定日期开始的前复权价格
```

## Stock_Base.price_after_report(date, code, index)

```
date：'2017-01-25'
code：6位股票代码
index： 0表示指定日期开始的第一天，-1表示当前价格
返回：价格, 从指定日期开始的前复权价格
```

## Stock_Base.get_yjbb_df(year)

来源东方财富网
```
year：2017 (int)
返回：dataframe：业绩报表（年报）
```

## Stock_Base.basics_df(date=None)
[详见](http://tushare.org/fundamental.html#id1)
```
date：’2017-01-01‘
返回：dataframe：所有股票的基本面情况
```

