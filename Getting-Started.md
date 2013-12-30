### Setting up the work-space
**Note**: At the moment, only NetBeans projects are supported. Support for Eclipse and Maven Projects is on the way.

BukkitLib has to be added to the classpath at compile-time for it to function. There are several ways to achieve this but the easiest is through the use of **build.xml** in your project directory.
If you haven't already, create a project and name it anything you like. Now browse to the project directory and open the file **build.xml** Scroll all the way to the very last section. And copy-paste this piece of code just above ```</project>```.

```xml
<target name="-post-jar">
	<echo level="info" message="---- Finalizing Build" />
	
	<!-- Rename unmapped (no libaries) .jar file -->
	<copy file="${dist.jar}" tofile="${dist.dir}/${ant.project.name}-unmapped.jar" />
	<delete file="${dist.dir}/${ant.project.name}.jar" />
	
	<!-- Generate mapped (with libraries) .jar file -->
	<jar compress="${jar.compress}"  destfile="${dist.jar}">
		
		<zipfileset src="${dist.dir}/${ant.project.name}-unmapped.jar" excludes="META-INF/*" />
		
		<zipgroupfileset dir="${dist.dir}/lib/" includes="BukkitLib*" />
		
		<manifest>
			<attribute name="Main-Class" value="${main.class}" />
		</manifest>
	</jar>
	
	<!-- Delete /dist/README.txt -->
	<delete file="${dist.dir}/README.TXT" />
	
	<!-- Delete /dist/lib folder -->
	<delete dir="${dist.dir}/lib/" />
	
	<echo level="info" message="---- Done" />
</target>
```

This code snippet does three things:
* Cleans up the _/dist_ folder where your plugin archives are located.
* Adds any dependency starting with _BukkitLib_ to the classpath.
* Keeps a copy of the unmapped (without any added dependencies) archive  as _/dist/[projectname]-unmapped.jar_
Of course, feel free to modify and tweak to your likings.

### Adding BukkitLib as a dependency
Firstly, download the latest version of BukkitLib [here](https://github.com/Pravian/BukkitLib/wiki). Now, start up NetBeans and open your project. From the top menu click on **File** and from the submenu, select **Project Properties**. From the properties window which will appear, navigate to **Libraries**. Click on **Add Library**. From here, you can create a new library for BukkitLib. Make sure the name of the library starts with **BukkitLib** (For example: _BukkitLib-1.7.jar_) so that it will be added to the classpath at compile time. It is suggested that you also add the BukkitLib Javadoc to the library under the **Javadoc** tab.

### IMPORTANT: Initializing BukkitLib
Before any other calls to BukkitLib classes and methods, you should first initialize BukkitLib. This is incredibly easy to do but should _always_ be done.

In your main plugin class. Navigate to your ```onEnable()``` method. Anywhere you like, add ```BukkitLib.init(this)```. This sets BukkitLib up to use and starts the internal metrics.

Previous: [[About]], Next: [[Extending BukkitPlugin]]
