## Kích thước các thẻ trong `.stats`

| Thẻ   | 390 px (rộng × cao) | 1280 px (rộng × cao) |
|-------|---------------------|----------------------|
| Thẻ 1 | 171 × 109.2 px      | 405.3 × 86.8 px      |
| Thẻ 2 | 171 × 109.2 px      | 405.3 × 86.8 px      |
| Thẻ 3 | 358 × 86.8 px       | 405.3 × 86.8 px      |

## Vì sao hai thẻ cùng hàng cao bằng nhau?

Không cần đặt `height`, vì:

- `.stats` là hộp linh hoạt.
- `align-items` có giá trị mặc định là `stretch`.
- Do đó, các thẻ cùng hàng tự giãn chiều cao theo thẻ cao nhất trên hàng đó.