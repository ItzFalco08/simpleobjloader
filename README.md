# Simple and Fast OBJ File Loader

## License
**MIT License** — see [LISENSE](LISENSE)


## Function Definition
```cpp
void loadObj(const char* objPath, std::vector<Vertex>& vertices, std::vector<unsigned int>& indices);
```

## 🚀 Performance Test

| Test Data      | Vertices   | Indices    | Time Taken | Data Source |
|:--------------|:----------:|:----------:|:----------:|:------------|
| 20,000,000 lines | 10,951,291 | 38,277,738 | ~6 seconds | [powerplant.obj](https://casual-effects.com/g3d/data10/research/model/powerplant/powerplant.zip) |

## Author
- ItzFlco08 (github)