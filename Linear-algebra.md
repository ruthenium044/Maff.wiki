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

Rotate rad
```CPP
if(clockwise)
{
    angle = 2 * PI - angle;
}
x = vector.x * cos(angle) - vector.y * sin(angle);
y = vector.x * sin(angle) + vector.y * cos(angle);
```

Cross
```CPP
x = vector1.y * vector2.z - vector1.z * vector2.y;
y = vector1.z * vector2.x - vector1.x * vector2.z;
z = vector1.x * vector2.y - vector1.y * vector2.x;
```

Look at
```CPP
dir = focusPoint - vector;
angle = Angle(forward, dir);

clockwise = false;
if(Cross(forward, dir).z < 0)
{
    clockwise = true;
}
Rotate();
```

Translate
```CPP
position.x + vector.x;
position.y + vector.y;
position.z + vector.z;
```

