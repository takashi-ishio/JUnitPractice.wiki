
# PrimeNumbers.isPrime の実装例

## バグのある実装例1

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

## バグのある実装例2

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

## テストを通過する実装例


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
