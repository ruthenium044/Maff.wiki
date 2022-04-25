

Distance
```CPP
sqrt(pow(x1 - x2, 2) + pow(y1 - y2, 2));
```

Normal
```CPP
vector.x /= dist;
vector.y /= dist;
```

Dot
```CPP
vector1.x * vector2.x + vector1.y * vector2.y;
```

Angle rad
```CPP
acos(Dot(vector1, vector2) / Dist(vector.zero, vector1) * Dist(vector.zero, vector2));
```

Rad to deg
```CPP
value *= 180 / PI;
```

Deg to rad
```CPP
value *= PI / 180;
```

