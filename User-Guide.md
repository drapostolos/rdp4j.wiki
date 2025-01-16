## Remote Directory Poller for Java (**rdp4j**)

This library is a Java [SPI](http://en.wikipedia.org/wiki/Service_provider_interface) for listening on REMOTE directories for events such as:
* File Added
* File Modified
* File Removed
* Raise and Cease of I/O errors.

Any user [comments](https://github.com/drapostolos/rdp4j/wiki/User-Guide#you-got-questionsfeedbackrequests) or contributions are highly welcome!

The remote directory can be on a remote file-system accessed by Ftp/Http/Ssh/Telnet (etc.). In other words it's a directory which the client has no control of and therefor polling for its changes is the only option.

The **rdp4j** library handles the actual polling and event notification mechanism. The client needs to implement the two interfaces below, to provide the means of listing files on the remote directory.
    
```java
    public interface PolledDirectory {
        Set<FileElement> listFiles() throws IOException;
    }
```

```java
    public interface FileElement {
        long lastModified() throws IOException;
        boolean isDirectory();
        String getName();
    }
```

See below for Usage Examples.

### API-DOCS
Latest javadoc is [here](http://www.labelscans.com/javadoc/latest/apidocs/).

### You got Questions/Feedback/Requests?
Please create a "new issue" in the issue tracker [here at github](https://github.com/drapostolos/rdp4j/issues), for any communication. 

### Maven artifact
**rdp4j** is deployed in maven central repository: https://oss.sonatype.org/. 
Add the following in your 

pom.xml:

```xml
    <dependency>
        <groupId>com.github.drapostolos</groupId>
        <artifactId>rdp4j</artifactId>
        <version>0.3.0</version>
    </dependency>
```

gradle.build:
```
implementation 'com.github.drapostolos:rdp4j:0.3.0'
```

### Change Log

**Version 0.3.0**

See [release 0.3.0](https://github.com/drapostolos/rdp4j/releases/tag/rdp4j-0.3.0) 

**Version 0.2.1**
* New features, enhancements:  
    * Issue [#3 Making start()/stop() non-blocking](../issues/3) 
    * Issue [#13 Switch to gradle ](../issues/13)
* Bugfixes: 
    * Fixed issue [#9 DirectoryPoller exposed prematurely in BeforeStartEvent](https://github.com/drapostolos/rdp4j/pull/9)
    * Fixed issue [#8 DirectoryPoller hangs if stop() method called from within a Listener](https://github.com/drapostolos/rdp4j/pull/8)
    * Fixed issue [#7 Internal ExecutorService is never shutdown](https://github.com/drapostolos/rdp4j/pull/7)

**
**Version 0.0.8**

First version

### Logging
SLF4J is used as logging system. Clients needs to configure it according to: [SLF4J Manual](http://www.slf4j.org/manual.html#projectDep)

### FAQ
**Q:** Can the current state of a DirectoryPoller be persisted? and later picked up be another DirectoryPoller instance (different JVM)?

**A:** Yes, as of version 0.3.0. See these PRs for examples:
* Add basic API to set/get start/end state of a DirectoryPoller. [#26](https://github.com/drapostolos/rdp4j/pull/26)
* Added simple file persisting mechanism. [#27](https://github.com/drapostolos/rdp4j/pull/26)

## Usage Examples

### Java File Adapter
The library comes pre-packed with an adapter for Java's `java.io.File` class called `JavaIoFileAdapter`,
which implements the two interfaces above: `PolledDirectory` and `FileElement`. The purpose of this adapter is to provide simple working examples how to configure and use the `DirectoryPoller` class. The examples can be applied for any other providers of `PolledDirectory` and `FileElement`.

The below example, monitors a directory on your local file system. Replace the `"C:\\temp\\watched"` with
a directory on your local file-system.

```java
    package examples;
    
    import java.io.File;
    import java.util.concurrent.TimeUnit;
    import com.github.drapostolos.rdp4j.DirectoryPoller;
    import com.github.drapostolos.rdp4j.JavaIoFileAdapter;
    
    public class JavaIoFileExample {
    
        public static void main(String[] args) throws Exception {
            DirectoryPoller dp = DirectoryPoller.newBuilder()
                .addPolledDirectory(new JavaIoFileAdapter(new File("C:\\temp\\watched")))
                .addListener(new MyListener())
                .setPollingInterval(2, TimeUnit.SECONDS)
                .start();
            /* 
             * while sleeping here, manually add/remove/modify files
             * in the "C:\\temp\\watched" directory and watch the output 
             * in the console window. 
             */
            TimeUnit.MINUTES.sleep(2);
            
            dp.stop();
        }
    }
```

Where `MyListener` implements the `DirectoryListener`, `IoErrorListener`, `InitialContentListener` callback interfaces. See below chapter for list off all callback/listener interfaces available. Here is the implementation of `MyListener`:

```java
    package examples;

    import com.github.drapostolos.rdp4j.*;
    
    public class MyListener implements DirectoryListener, IoErrorListener, InitialContentListener {
        
        @Override
        public void fileAdded(FileAddedEvent event) {
            System.out.println("Added: " + event.getFileElement());
        }
        
        @Override
        public void fileRemoved(FileRemovedEvent event) {
            System.out.println("Removed: " + event.getFileElement());
        }
        
        @Override
        public void fileModified(FileModifiedEvent event) {
            System.out.println("Modified: " + event.getFileElement());
        }
        
        @Override
        public void ioErrorCeased(IoErrorCeasedEvent event) {
            System.out.println("I/O error ceased.");
        }
        
        @Override
        public void ioErrorRaised(IoErrorRaisedEvent event) {
            System.out.println("I/O error raised!");
            event.getIoException().printStackTrace();
        }
        
        @Override
        public void initialContent(InitialContentEvent event) {
            System.out.println("initial Content: ^");
        }
    }
```

### Java File Adapter - continued.

Another example that showcase a few more configuration possibilities:

```java
    package examples;
    
    import java.io.File;
    import java.util.concurrent.TimeUnit;
    
    import com.github.drapostolos.rdp4j.DirectoryPoller;
    import com.github.drapostolos.rdp4j.RegexFileFilter;
    import com.github.drapostolos.rdp4j.JavaIoFileAdapter;
    
    public class JavaIoFileExample2 {
        
        public static void main(String[] args) throws Exception {
            DirectoryPoller dp = DirectoryPoller.newBuilder()
                // add multiple directories to poll
                .addPolledDirectory(new JavaIoFileAdapter(new File("C:\\temp\\watched")))
                .addPolledDirectory(new JavaIoFileAdapter(new File("C:\\temp\\watched2")))
                .addListener(new MyListener())

                // set other settings
                .setPollingInterval(2, TimeUnit.SECONDS)
                .enableFileAddedEventsForInitialContent() // optional (disabled by default). FileAddedEvents fired for directories initial content.
                .enableParallelPollingOfDirectories() // optional (disabled by default). 
                .setDefaultFileFilter(new RegexFileFilter(".*xml")) // optional. Only consider files ending with "xml".
                .setThreadName("some-name") // sets the name of the the polling thread
                
                // start the directory poller
                .start();
                
                /* 
                 * while sleeping here, manually add/remove/modify files,
                 * that matches the RegexFileFilter, in the "C:\\temp\\watched" 
                 * directory and watch the output in the console window. 
                 */
                TimeUnit.MINUTES.sleep(5);
                
                dp.stop();
        }
    }
```

### Rdp4jListeners
Here are the current available callback/listener interfaces (see All Known Subinterfaces in [javadoc](http://www.labelscans.com/javadoc/latest/apidocs/com/github/drapostolos/rdp4j/Rdp4jListener.html))

```java
    public interface DirectoryListener extends Rdp4jListener{
        void fileAdded(FileAddedEvent event);
        void fileRemoved(FileRemovedEvent event);
        void fileModified(FileModifiedEvent event);
    }
```

```java
    public interface DirectoryPollerListener extends Rdp4jListener{
        void beforeStart(BeforeStartEvent event);
        void afterStop(AfterStopEvent event);
    }
```

```java
    public interface InitialContentListener extends Rdp4jListener{
        void initialContent(InitialContentEvent event);
    }
```

```java
    public interface IoErrorListener extends Rdp4jListener{
        void ioErrorRaised(IoErrorRaisedEvent event);
        void ioErrorCeased(IoErrorCeasedEvent event);
    }
```

```java
    public interface PollCycleListener extends Rdp4jListener{
        void beforePollingCycle(BeforePollingCycleEvent event);
        void afterPollingCycle(AfterPollingCycleEvent event);
    }
```

### FtpPolledDirectory
Here is a real life implementation using apache commons-net FtpClient. 
Add this in your pom.xml:

```xml
    <dependency>
        <groupId>commons-net</groupId>
        <artifactId>commons-net</artifactId>
        <version>3.3</version>
        <scope>test</scope>
    </dependency>
```

Start polling FTP server as follow:

```java
    package examples;
    
    import java.util.concurrent.TimeUnit;
    import com.github.drapostolos.rdp4j.DirectoryPoller;
    import com.github.drapostolos.rdp4j.spi.PolledDirectory;
    
    public class FtpExample {
        
        public static void main(String[] args) throws Exception {
            String host = "ftp.cs.brown.edu";
            String workingDirectory = "pub/papers/compgeo/jgaa/accepted/2002/CVS";
            String username = "anonymous";
            String password = "anonymous";
            PolledDirectory polledDirectory = new FtpDirectory(host, workingDirectory, username, password);
            
            DirectoryPoller dp = DirectoryPoller.newBuilder()
                .addPolledDirectory(polledDirectory)
                .addListener(new MyListener())
                .enableFileAddedEventsForInitialContent()
                .setPollingInterval(10, TimeUnit.MINUTES)
                .start();
                
            TimeUnit.HOURS.sleep(2);
            
            dp.stop();
        }
    }
```

Where `FtpDirectory` is as follow:

```java
    package examples;
    
    import java.io.IOException;
    import java.util.LinkedHashSet;
    import java.util.Set;
    
    import org.apache.commons.net.ftp.FTPClient;
    import org.apache.commons.net.ftp.FTPFile;
    import org.apache.commons.net.ftp.FTPReply;
    
    import com.github.drapostolos.rdp4j.spi.FileElement;
    import com.github.drapostolos.rdp4j.spi.PolledDirectory;
    
    public class FtpDirectory implements PolledDirectory{
        private String host;
        private String workingDirectory;
        private String username;
        private String password;
    
        public FtpDirectory(String host, String workingDirectory, String username, String password) {
            this.host = host;
            this.workingDirectory = workingDirectory;
            this.username = username;
            this.password = password;
        }
    
        public Set<FileElement> listFiles() throws IOException {
            FTPClient ftp = null;
            try{
                ftp = new FTPClient();
                ftp.connect(host);
                if (!FTPReply.isPositiveCompletion(ftp.getReplyCode())) {
                    ftp.disconnect();
                    throw new IOException("Exception when connecting to FTP Server: " + ftp);
                }
                ftp.login(username, password);
                ftp.changeWorkingDirectory(workingDirectory);
                
                Set<FileElement> result = new LinkedHashSet<FileElement>();
                for(FTPFile file : ftp.listFiles(workingDirectory)){
                    result.add(new FtpFile(file));
                }
                return result;
            } catch (Exception e){
                throw new IOException(e);
            } finally {
                try {
                    if(ftp.isConnected()) {
                        ftp.disconnect();
                    }
                } catch(Throwable t) {
                    // do nothing
                }
            }
        }
    }
```

Where `FtpFile` is as follow:

```java
    package examples;
    
    import java.io.IOException;
    import org.apache.commons.net.ftp.FTPFile;
    import com.github.drapostolos.rdp4j.spi.FileElement;
    
    public class FtpFile implements FileElement{
        private final FTPFile file;
        private final String name;
        private final boolean isDirectory;
        
        public FtpFile(FTPFile file) {
            this.file = file;
            this.name = file.getName();
            this.isDirectory = file.isDirectory();
        }
        
        @Override
        public long lastModified() throws IOException {
            return file.getTimestamp().getTimeInMillis();
        }
        
        @Override
        public boolean isDirectory() {
            return isDirectory;
        }
        
        @Override
        public String getName() {
            return name;
        }
        
        @Override
        public String toString() {
            return file.toString();
        }
    }
```

### SftpPolledDirectory
Have a look at this github repository for an example of SFTP. 

<https://github.com/OhadR/rdp4j-client/tree/master/src/main/java/example/sftp>

Thanks [OhadR](https://github.com/OhadR) for this example!

### Default State Persister
There is a defaullt persisting mechanism, that can persist the state of each `PolledDirectory` to file, which can later be used by another instance of the `DirectoryPoller` (in a different JVM for example).

Usage Example See these PRs:

* Add basic API to set/get start/end state of a DirectoryPoller. [#26](https://github.com/drapostolos/rdp4j/pull/26)
* Added simple file persisting mechanism. [#27](https://github.com/drapostolos/rdp4j/pull/27)


### HttpPolledDirectory
Here is a real life implementation using HTTP to monitor a nexus repository.

Start polling the Nexus url as follow:
   
```java
    package examples;
    
    import java.util.concurrent.TimeUnit;
    import com.github.drapostolos.rdp4j.DirectoryPoller;
    
    public class NexusExample {
        
        public static void main(String[] args) throws Exception {
            String nexusUrl = "https://oss.sonatype.org/content/repositories/snapshots/com/github";
            DirectoryPoller dp = DirectoryPoller.newBuilder()
                .addPolledDirectory(new NexusDirectory(nexusUrl))
                .addListener(new MyListener())
                .enableFileAddedEventsForInitialContent()
                .enableParallelPollingOfDirectories()
                .setPollingInterval(10, TimeUnit.SECONDS)
                .start();
            
            TimeUnit.HOURS.sleep(2);
            
            dp.stop();
        }
    }
```

Where `NexusDirectory` is as follow:

```java
    package examples;
    
    import java.io.IOException;
    import java.io.InputStream;
    import java.net.MalformedURLException;
    import java.net.URL;
    import java.text.ParseException;
    import java.util.Scanner;
    import java.util.Set;
    import com.github.drapostolos.rdp4j.spi.FileElement;
    import com.github.drapostolos.rdp4j.spi.PolledDirectory;
    
    public class NexusDirectory implements PolledDirectory{
        private URL nexusUrl;
        
        public NexusDirectory(String url) throws MalformedURLException {
            nexusUrl = new URL(url);
        }
        
        @Override
        public Set<FileElement> listFiles() throws IOException {
            InputStream is = null;
            try {
                is = nexusUrl.openConnection().getInputStream();
                String html = new Scanner(is, "UTF-8").useDelimiter("\\A").next();
                return NexusHtmlParser.listNexusFiles(html);
            } catch (ParseException e) {
                throw new IOException(e);
            } finally {
                if(is != null){
                    is.close();
                }
            }
        }
    }
```

Where `NexusHtmlParser` is as follow:

```java
    package examples;
    
    import java.text.ParseException;
    import java.text.SimpleDateFormat;
    import java.util.LinkedHashSet;
    import java.util.Locale;
    import java.util.Set;
    import java.util.regex.Matcher;
    import java.util.regex.Pattern;
    import com.github.drapostolos.rdp4j.spi.FileElement;
    
    public class NexusHtmlParser {
        private static final Pattern pattern = Pattern.compile("<a href=\"(http.*?)\">(.*?)</a>\\s+</td>\\s+<td>(.*?)\\s+</td>", Pattern.DOTALL);
        private static SimpleDateFormat dateFormatter = new SimpleDateFormat("EEE MMM dd HH:mm:ss zzz yyyy", Locale.US);
        private NexusHtmlParser() { /* Not meant for instantiation */ }
        
        public static Set<FileElement> listNexusFiles(String html) throws ParseException {
            Set<FileElement> result = new LinkedHashSet<FileElement>();
            Matcher matcher = pattern.matcher(html);
            while(matcher.find()){
                String path = matcher.group(1);
                String name = matcher.group(2);
                
                String timestamp = matcher.group(3).trim();
                if (timestamp.contains(" CST ")) {
                    timestamp = timestamp.replace("CST", "GMT+08:00");
                    dateFormatter = new SimpleDateFormat("EEE MMM dd HH:mm:ss zzzzzzzzz yyyy", Locale.US);
                }
                long lastModified = dateFormatter.parse(timestamp).getTime();
                result.add(new NexusFile(path, name, lastModified));
            }
            return result;
        }
    }
```

Where `NexusFile` is as follow:

```java
    package examples;
    
    import java.io.IOException;
    import java.util.Date;
    import com.github.drapostolos.rdp4j.spi.FileElement;
    
    public class NexusFile implements FileElement{
        private String path;
        private String name;
        private long lastModified;
        
        public NexusFile(String path, String name, long lastModified) {
            this.path = path;
            this.name = name;
            this.lastModified = lastModified;
        }
        
        @Override
        public long lastModified() throws IOException {
            return lastModified;
        }
        
        @Override
        public boolean isDirectory() {
            return true;
        }
        
        @Override
        public String getName() {
            return name;
        }
        
        @Override
        public String toString() {
            return new Date(lastModified) + " " + path;
        }
    }
```