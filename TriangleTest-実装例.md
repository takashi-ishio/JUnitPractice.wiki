
# TriangleTest 実装コード

Triangle クラスのテストケースとして、基本的な実行を記述すると次のようになります。

```
package example;


import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import example.Triangle.Type;

/**
 * Triangle クラスに対するテストを記述したクラス。
 * 歴史的に、テスト対象クラス (Class under test) の名称の後ろに Test を付けることが多い。
 */
public class TriangleTest {
	
	/**
	 * 正三角形が正しく認識できるかを確認するテストの例
	 */
	@Test
	public void testEquilateral() {
		Assertions.assertEquals(Type.Equilateral, Triangle.getType(10, 10, 10));
		Assertions.assertEquals(Type.Equilateral, Triangle.getType(1, 1, 1));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(0, 0, 0), "3辺が0の場合、正三角形ではない");
		Assertions.assertEquals(Type.Invalid, Triangle.getType(-1, -1, -1), "3辺が負の場合、正三角形ではない");
	}
	
	/**
	 * 二等辺三角形が正しく認識できるかを確認するテスト
	 */
	@Test
	public void testIsosceles() {
		Assertions.assertEquals(Type.Isosceles, Triangle.getType(10, 7, 7));
		Assertions.assertEquals(Type.Isosceles, Triangle.getType(7, 10, 7));
		Assertions.assertEquals(Type.Isosceles, Triangle.getType(7, 7, 10));

		Assertions.assertEquals(Type.Invalid, Triangle.getType(10, -7, -7));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(-7, 10, -7));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(-7, -7, 10));

		Assertions.assertEquals(Type.Invalid, Triangle.getType(2, 1, 1));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(1, 2, 1));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(1, 1, 2));
	}
	
	/**
	 * 不等辺三角形が正しく認識できるかを確認するテスト
	 */
	@Test
	public void testScalene() {
		Assertions.assertEquals(Type.Scalene, Triangle.getType(3, 4, 5));
		Assertions.assertEquals(Type.Scalene, Triangle.getType(4, 5, 3));
		Assertions.assertEquals(Type.Scalene, Triangle.getType(5, 3, 4));

		Assertions.assertEquals(Type.Invalid, Triangle.getType(0, 1, 2));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(1, 2, 0));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(2, 0, 1));

		Assertions.assertEquals(Type.Invalid, Triangle.getType(1, 2, 5));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(2, 5, 1));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(5, 1, 2));

		Assertions.assertEquals(Type.Invalid, Triangle.getType(-3, -4, -5));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(-4, -5, -3));
		Assertions.assertEquals(Type.Invalid, Triangle.getType(-5, -3, -4));
	}
	
}
```
