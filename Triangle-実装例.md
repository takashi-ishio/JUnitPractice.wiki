# 実装コード例

以下のコードで Triangle クラスの getType メソッドを置き換えてみてください。
もしテストが十分に用意されていれば、「バグのある実装例」ではテストが失敗するはずです。

## バグのある実装例1

```
	public static Type getType(int a, int b, int c) {
		// 注意！ この実装は不完全です。
		if (a + b <= c || b + c <= a || c + a <= b) {
			return Type.Invalid;
		}
		
		if (a==b && b==c) {
			return Type.Equilateral;
		} else if (a==b || b==c || c==a) {
			return Type.Isosceles;
		} else {
			return Type.Scalene; 
		}
	}
```


## バグのある実装例2

```
	public static Type getType(int a, int b, int c) {
		// 注意！ この実装は不完全です。
		if (a <= 0 || b <= 0 || c <= 0) {
			return Type.Invalid;
		}
		if (a + b < c || b + c < a || c + a < b) {
			return Type.Invalid;
		}
		
		if (a==b && b==c) {
			return Type.Equilateral;
		} else if (a==b || b==c || c==a) {
			return Type.Isosceles;
		} else {
			return Type.Scalene; 
		}
	}
```

## テストを通過する実装例

```
	public static Type getType(int a, int b, int c) {
		if (a <= 0 || b <= 0 || c <= 0) {
			return Type.Invalid;
		}
		if (a + b <= c || b + c <= a || c + a <= b) {
			return Type.Invalid;
		}
		
		if (a==b && b==c) {
			return Type.Equilateral;
		} else if (a==b || b==c || c==a) {
			return Type.Isosceles;
		} else {
			return Type.Scalene; 
		}
	}
```
