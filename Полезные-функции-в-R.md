## Функция lm.
[Подробно](https://stat.ethz.ch/R-manual/R-devel/library/stats/html/lm.html)

Используется, чтобы подобрать линейную модель.
Пусть регрессионная модель — ортогональный полином заданной степени n

```cpp

n <- 3
len <- 24
x = runif(len)
y = x^3 + 0.1*x^2 + runif(len, min = -0.1, max = 0.1)
plot(x, y)
s <- seq(from = 0, to = 1, length = 50)
lines(s, s^3 + 0.1*s^2, lty = 2)

m <- lm(y ~ poly(x, n))
lines(s, predict(m, list(x = s)), col = "green")
```
![Результат](http://clip2net.com/clip/m0/a2f65-clip-16kb.jpg?nocache=1)

```cpp
summary(m)
```
![](http://clip2net.com/clip/m0/9d158-clip-41kb.png?nocache=1)
