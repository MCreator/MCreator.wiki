1. Clone the repository using `git clone --recursive https://github.com/MCreator/MCreator.git`
2. Open the project folder in IDEA and import Gradle project
3. Wait for the IDEA to completely index and import the project
4. Add new SDK called `mcreator_sdk16`
    - `<MCreator workspace root>\jdk\jdk16_win_64` - For 64-bit Windows
    - `<MCreator workspace root>\jdk\jdk16_mac_64` - For 64-bit MacOS
    - `<MCreator workspace root>\jdk\jdk16_linux_64` - For 64-bit Linux
5. Set project SDK to `mcreator_sdk` (from Project Structure -> Project SDK)
6. Go to File -> Settings -> Build, Execution, Deployment -> Build Tools -> Gradle -> Gradle projects -> MCreator
    - 6.1. Set _Build and run using_ and _Run tests using_ to _Intellij IDEA_
    - 6.2. Set _Gradle JVM_ to _Project SDK_
7. Wait for the IDEA to index the SDK
8. Click Build -> Build project

Use provided run configurations to run MCreator when developing.