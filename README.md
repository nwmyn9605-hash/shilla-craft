name: Build Shilla Craft

on:
  workflow_dispatch:
  push:
    paths:
      - 'ShillaCraft-Development-Package-v0.2.zip'
      - '.github/workflows/build.yml'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.14'

      - name: Extract project
        run: |
          unzip -q ShillaCraft-Development-Package-v0.2.zip -d project

      - name: Build mod
        run: gradle -p project build

      - uses: actions/upload-artifact@v4
        with:
          name: ShillaCraft-JAR
          path: project/build/libs/*.jar
