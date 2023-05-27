This plugin has a simple API. The API can be used to call Ragnarök from other plugins. It's a 1:1 representation of the commands.

## Maven
Before you can use the API, you must first include the _Ragnarok_ Artifact into your plugin build. For this you must add the following lines to your _pom.xml_ file.

    <repositories>
        ....
        <!-- This adds the Polarwolf repository to the build -->
        <repository>
            <id>polarwolf-repo</id>
            <url>https://polarwolf.de/mvn-repo/</url>
        </repository>
        ....
    </repositories>

    <dependencies>
        ....
        <!--This adds Ragnarok to the build -->
        <dependency>
            <groupId>de.polarwolf</groupId>
            <artifactId>Ragnarok</artifactId>
            <version>2.0</version>
            <scope>provided</scope>
        </dependency>
        ....
    </dependencies>

## Provider
To use the RagnarokAPI, you must fetch the RagnarokAPI-Object first.

    RagnarokAPI rAPI = RagnarokProvider.getAPI();

With this API-Object you can execute all functions as described in the following chapter.

## API
The API delivers the following functions:

    public boolean isReady()
    public boolean isShutdownRunning()
    public boolean startShutdown(CommandSender initiator) throws LibSequenceRunException
    public void cancelShutdown(CommandSender initiator) throws LibSequenceRunException
    public void abortShutdown(CommandSender initiator) throws LibSequenceRunException
    public boolean toogleShutdown(CommandSender initiator) throws LibSequenceRunException
    public void reload() throws LibSequenceException
    public boolean isDisabled()

## Example
To start a Ragnarök shutdown initiated from the given _Player_, you can use the following code:

    RagnarokAPI rAPI = RagnarokProvider.getAPI();
    rAPI.startShutdown(player);

