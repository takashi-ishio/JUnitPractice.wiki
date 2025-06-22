
# PrimeNumbers

## isPrime のバグのある実装例1

リポジトリに元々含まれているコードと同一です。

```
	public static boolean isPrime(int n) {
		// 注意! この実装は不完全です。
		int s = (int)Math.sqrt(n);
		for (int i=2; i<=s; i++) {
			if (n % i == 0) {
				return false;
			}
		}
		return true;
	}
```

## isPrime のバグのある実装例2

```
	public static boolean isPrime(int n) {
		if (n < 2) {
			return false;
		}
		int s = (int)Math.sqrt(n);
		for (int i=2; i<=s; i++) {
			if (n % s == 0) {
				return false;
			}
		}
		return true;
	}
```

## isPrime の実装例

テストを通過するはずの実装です。

```
	public static boolean isPrime(int n) {
		if (n < 2) {
			return false;
		}
		int s = (int)Math.sqrt(n);
		for (int i=2; i<=s; i++) {
			if (n % i == 0) {
				return false;
			}
		}
		return true;
	}
```
