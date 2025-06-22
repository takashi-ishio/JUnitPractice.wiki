
# PrimeNumbersTest の実装例

テストコードを記述した例です。
テストメソッドを、入力データの種類別に分けて記述しています。

```
package example;

import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;

public class PrimeNumbersTest {

	/**
	 * 小さな素数のテスト
	 */
	@Test
	public void testBasicPrimeNumbers() {
		Assertions.assertTrue(PrimeNumbers.isPrime(2));
		Assertions.assertTrue(PrimeNumbers.isPrime(3));
		Assertions.assertTrue(PrimeNumbers.isPrime(5));
		Assertions.assertTrue(PrimeNumbers.isPrime(7));
		Assertions.assertTrue(PrimeNumbers.isPrime(11));
		Assertions.assertTrue(PrimeNumbers.isPrime(13));

		Assertions.assertFalse(PrimeNumbers.isPrime(1));
		Assertions.assertFalse(PrimeNumbers.isPrime(4));
		Assertions.assertFalse(PrimeNumbers.isPrime(6));
		Assertions.assertFalse(PrimeNumbers.isPrime(33));
	}

	/**
	 * 偶数のテスト
	 */
	@Test
	public void testEven() {
		for (int i=2; i<100; i++) {
			Assertions.assertFalse(PrimeNumbers.isPrime(i*2));
		}
	}


	/**
	 * 合成数のテスト
	 */
	@Test
	public void testCompoundNumbers() {
		Assertions.assertFalse(PrimeNumbers.isPrime(2 * 3 * 5));
		Assertions.assertFalse(PrimeNumbers.isPrime(3 * 11));
	}

	/**
	 * 素数の積 + 1 で作られる素数
	 */
	@Test
	public void testPrimeNumbers() {
		Assertions.assertTrue(PrimeNumbers.isPrime(2 * 3 * 5 + 1));
		Assertions.assertTrue(PrimeNumbers.isPrime(2 * 3 * 5 * 7 + 1));
	}


	/**
	 * 正の整数ではない数のテスト
	 */
	@Test
	public void testNonpositiveNumbers() {
		Assertions.assertFalse(PrimeNumbers.isPrime(0));
		Assertions.assertFalse(PrimeNumbers.isPrime(-1));
	}
}
```
