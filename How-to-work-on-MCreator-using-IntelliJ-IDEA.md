1. Clone the repository using `git clone --recursive https://github.com/MCreator/MCreator.git`
2. Open the project folder in IDEA and import the Gradle project (if you don't have a JVM to run Gradle, you will need to install one for the Java version MCreator currently uses)
3. Wait for IDEA to completely index and import the project
4. In IDEA, add a new SDK called `mcreator_jbr`
      - `<MCreator workspace root>\jdk\jbr_win_64` - For 64-bit Windows       
      - `<MCreator workspace root>\jdk\jbr_mac_aarch64\Contents\Home` - For macOS (Apple Silicon)                                                       
      - `<MCreator workspace root>\jdk\jbr_mac_x64\Contents\Home` - For macOS (Intel)                                                                     
      - `<MCreator workspace root>\jdk\jbr_linux_64` - For 64-bit Linux     
5. Set project SDK to `mcreator_jbr` (from Project Structure -> Project SDK)
6. Go to File -> Settings -> Build, Execution, Deployment -> Build Tools -> Gradle -> Gradle projects -> MCreator
    - 6.1. Set _Build and run using_ and _Run tests using_ to _Intellij IDEA_
    - 6.2. Set _Gradle JVM_ to _Projeck SDK_
7. Wait for IDEA to index the SDK
8. Click Build -> Build project

Use the provided run configurations to run MCreator when developing.