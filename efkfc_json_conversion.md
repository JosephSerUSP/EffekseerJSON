# Converting Between .efkfc and .json

This document outlines the process of converting animation files from the binary `.efkfc` format to a human-readable `.json` format and vice versa. This conversion can be useful for debugging, version control, and creating custom tooling.

## .efkfc File Structure

The `.efkfc` file format is a binary format used by Effekseer to store animation data. The file is structured as follows:

*   **version (int32)**: The version of the file format.
*   **controlPoints_count (uint32)**: The number of control points in the animation curve.
*   **controlPoints (array of doubles)**: The control points of the animation curve. Each point consists of four double-precision floating-point numbers.
*   **knotValues_count (uint32)**: The number of knot values in the animation curve.
*   **knotValues (array of doubles)**: The knot values of the animation curve.
*   **order (int32)**: The order of the curve.
*   **step (int32)**: The step of the curve.
*   **type (int32)**: The type of the curve.
*   **dimension (int32)**: The dimension of the curve.

## Proposed .json Structure

The following JSON structure is proposed to represent the data from an `.efkfc` file:

```json
{
  "version": 1,
  "controlPoints": [
    [0.0, 0.0, 0.0, 0.0],
    [1.0, 1.0, 1.0, 1.0]
  ],
  "knotValues": [0.0, 1.0],
  "order": 2,
  "step": 1,
  "type": 0,
  "dimension": 3
}
```

## Converting from .json to .efkfc

To convert a `.json` file to an `.efkfc` file, you will need to read the JSON data and write it to a binary file in the format described above. This can be done using a variety of programming languages and libraries.

### C++ Example

```cpp
#include <iostream>
#include <fstream>
#include <vector>
#include <iomanip> // for std::setw
#include "json.hpp" // A popular JSON library for C++

using json = nlohmann::json;

void convertJsonToEfkfc(const std::string& jsonPath, const std::string& efkfcPath) {
    std::ifstream i(jsonPath);
    json j;
    i >> j;

    std::ofstream o(efkfcPath, std::ios::binary);

    int32_t version = j["version"];
    o.write(reinterpret_cast<const char*>(&version), sizeof(version));

    std::vector<std::vector<double>> controlPoints = j["controlPoints"];
    uint32_t controlPointsCount = controlPoints.size();
    o.write(reinterpret_cast<const char*>(&controlPointsCount), sizeof(controlPointsCount));
    for (const auto& point : controlPoints) {
        o.write(reinterpret_cast<const char*>(point.data()), point.size() * sizeof(double));
    }

    std::vector<double> knotValues = j["knotValues"];
    uint32_t knotValuesCount = knotValues.size();
    o.write(reinterpret_cast<const char*>(&knotValuesCount), sizeof(knotValuesCount));
    o.write(reinterpret_cast<const char*>(knotValues.data()), knotValues.size() * sizeof(double));

    int32_t order = j["order"];
    o.write(reinterpret_cast<const char*>(&order), sizeof(order));

    int32_t step = j["step"];
    o.write(reinterpret_cast<const char*>(&step), sizeof(step));

    int32_t type = j["type"];
    o.write(reinterpret_cast<const char*>(&type), sizeof(type));

    int32_t dimension = j["dimension"];
    o.write(reinterpret_cast<const char*>(&dimension), sizeof(dimension));
}
```

## Converting from .efkfc to .json

To convert an `.efkfc` file to a `.json` file, you will need to read the binary data and write it to a text file in the JSON format described above. This can also be done using a variety of programming languages and libraries.

### C++ Example

```cpp
#include <iostream>
#include <fstream>
#include <vector>
#include "json.hpp" // A popular JSON library for C++

using json = nlohmann::json;

void convertEfkfcToJson(const std::string& efkfcPath, const std::string& jsonPath) {
    std::ifstream i(efkfcPath, std::ios::binary);
    json j;

    int32_t version;
    i.read(reinterpret_cast<char*>(&version), sizeof(version));
    j["version"] = version;

    uint32_t controlPointsCount;
    i.read(reinterpret_cast<char*>(&controlPointsCount), sizeof(controlPointsCount));
    std::vector<std::vector<double>> controlPoints(controlPointsCount, std::vector<double>(4));
    for (auto& point : controlPoints) {
        i.read(reinterpret_cast<char*>(point.data()), 4 * sizeof(double));
    }
    j["controlPoints"] = controlPoints;

    uint32_t knotValuesCount;
    i.read(reinterpret_cast<char*>(&knotValuesCount), sizeof(knotValuesCount));
    std::vector<double> knotValues(knotValuesCount);
    i.read(reinterpret_cast<char*>(knotValues.data()), knotValues.size() * sizeof(double));
    j["knotValues"] = knotValues;

    int32_t order;
    i.read(reinterpret_cast<char*>(&order), sizeof(order));
    j["order"] = order;

    int32_t step;
    i.read(reinterpret_cast<char*>(&step), sizeof(step));
    j["step"] = step;

    int32_t type;
    i.read(reinterpret_cast<char*>(&type), sizeof(type));
    j["type"] = type;

    int32_t dimension;
    i.read(reinterpret_cast<char*>(&dimension), sizeof(dimension));
    j["dimension"] = dimension;

    std::ofstream o(jsonPath);
    o << std::setw(4) << j << std::endl;
}
```

## Benefits of Using .json

There are several benefits to using `.json` files to store animation data:

*   **Human-Readable:** `.json` files are easy to read and understand, which can be helpful for debugging and troubleshooting.
*   **Version Control:** `.json` files can be easily version controlled using tools like Git, which makes it easy to track changes and collaborate with others.
*   **Tooling:** There are many existing tools for working with `.json` files, which can make it easy to create custom tools for working with animation data.

## Potential Challenges

There are a few potential challenges to be aware of when converting between `.efkfc` and `.json` files:

*   **Data Integrity:** It is important to ensure that the conversion process is accurate and does not introduce any errors into the data.
*   **Performance:** The conversion process can be slow, especially for large files.
*   **Tooling:** It may be necessary to create custom tools to work with the `.json` files.

## Integrating the Conversion Logic

The provided C++ examples can be integrated into the existing `EffekseerResourceConverter` tool. This would allow for a seamless conversion process that can be easily incorporated into the existing workflow.
