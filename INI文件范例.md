###INI文件范例

下面的INI文件内容展示了inilib INI各个变量类型及段的用法。

	// 此行是行注释，由双斜杠开头
	// 

	// 声明了一个叫 seg1 的数据段
	[seg1]




	// 下面是byte类型变量定义的演示
	//*************************************************************
	byte1tsn< byte> = 2

	// 使用了十六进制显示方式
	byte2tsn<byte&>= 52

	// 演示了在变量名和类型名之间可以插入空白符，数据可以分行书写
	byte3tsn 	<	byte > 		=
		4

	// 演示了变量名和类型名之间也可以不插入空白符
	byte4tsn<byte>=1

	// 演示了byte数组的写法，以及数据部分的分割符可以是空白符，也可以是逗号
	byte5tsn<byte>[4] = 33	 44	2,66
	
	// 演示了byte数组的数据部分可以分行
	byte6tsn<byte>[4] = 
		33,
		44,
		55, 66

	// 另一种分行方式
	byte7tsn<byte&> [ 4	] 	= 
		33,44,55,66

	// 分行
	byte8tsn<byte>[4] = 33,
		44,55, 
	66

	// 演示可以在类似位置插入空白符
	byte9tsn	<byte>	[	4	] 	= 
	33,44,55, 66

	// 演示数组中的十六进制用法
	byte10tsn	< byte&> [ 4 ] 	= 
		33,44,
		55, 66




	// 下面是int类型变量的定义演示
	//*************************************************************

	// 演示了int类型的十六进制用法
	int1tsn <int&> = ff2c

	// 演示数据分行的用法
	int2tsn<int>		= 
		128

	// 演示紧凑写法
	int3tsn<int>=255

	// 演示了int数组的用法，及数据分行的写法
	int4tsn<int>[4] = 
	1 2 3 4

	// 另一种分行的写法
	int5tsn<int> [4] = 1
	2
	3
	4

	// int数组的十六进制写法
	int6tsn<int&>[4] = ff, 
	fc, fd ec





	// 下面是bool类型变量的定义演示
	//*************************************************************

	bool1tsn <bool> = yes

	// bool数组的用法
	bool2tsn<bool> [4] = 1, no, 是, 否

	// 数据分行时的写法
	bool3tsn <  bool> = 
		false




	// 下面是double类型变量的定义演示
	//*************************************************************

	// 演示小数位数可以不同
	double1tsn <double> = 3.1415
	double2tsn<  double>= 3.14

	// 演示double数组的写法
	double3tsn<double>[3] = 3.2, 5.11, 6
	double4tsn<double>[4] = 56.12,
							138.3365,
							98.99,
							12.1



	// 下面是string类型变量的定义演示
	//*************************************************************

	string1tsn <string> = "Hello"
	string2tsn< string > = "Hello world!"

	// 演示字符串中存在需要转义的字符时的做法
	string3tsn<string> = "他说：\"Hello\" "
	string4tsn<string> = "2934792482094802394\"\[\] 923847"

	// 演示字符串折行(inilib读入这个变量数据时，会认为字符串中间有一个\r\n组合
	string5tsn<string> = "Hello 
	world!"

	// 演示string数组的写法
	string6tsn<string>[3] = "one", "two", "three"
	string7tsn<string>[3] = "one",
							"two",
							"three"



	// 下面是date类型变量的定义演示
	//*************************************************************

	// 演示只有日期的写法
	date1tsn <date> = "2014-07-21"
	// 演示有日期和时间的写法
	date2tsn <date+> = "2014-07-21 9:21:0"

	// 演示数组的写法
	date3tsn <date>[3] = "2000-4-14", "2001-1-1", "2000-08-04"
	date4tsn <date+>[2] = "1999-12-30 23:59:59", "2000-1-1 0:0:0"




	// 下面是struct类型变量的定义演示
	//*************************************************************

	sut1tsn<struct : bool, int, bool> = { true, 32, 是 }
	sut2tsn<struct: bool,    string>  = { yes, "OK" }

	// 演示struct变量的数据分行写法
	sut3tsn<struct: int, int, string> = 
		{ 1, 2, "OK" }
	sut4tsn<struct: int, int, string> =
	{
		1,
		2,
		"OK"
	}

	// 演示成员中有数组时的写法（数据部分需要用到圆括号）
	sut5tsn<struct: bool, int[2], string> = {yes, (10,11), "Hello world!"}
	sut5tsn<struct: bool, int, string[2]> = {yes, 10, ("Hello", "world!")}

	// 演示struct数组的写法(第二个成员使用了十六进制显示方式）
	sut6tsn<struct:bool, int&, byte>[3] = 
		{ yes, FFFC, 2},
		{ no, 0000, 1},
		{ false, 1, 3}

	sut7tsn<struct : int, int, int, date>[3] = 
	{
		1,2,3, "1982-3-23"
	},
	{
		2,3,4, "2011-4-5"
	},
	{
		3,4,5, "2048-4-21"
	}
	
	sut8tsn<struct : int, int>[3] = {1,2}, {2,3}, {3,4}

	// 演示struct数组的双向链表写法
	sut9tsn<struct# : int, int>[3] = 
		{1,2}, {2,3}, {3,4}




	// 下面是一个注释段，段名称是：~哈哈哈
	//*************************************************************
	[~哈哈哈]

	Hello world!


<br>
<br>

---
Last edit time : 2014/8/1
