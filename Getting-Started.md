### Setting up the work-space
BukkitLib has to be added to the classpath at compile-time for it to function. There are several ways to achieve this but the easiest is through the use of **build.xml** in your project directory.


```xml
    <target name="-post-jar">
        <echo level="info" message="---- Bukkit Build Generator, by Jerom van der Sar" />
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
        
        <!-- Delete README.txt -->
        <delete file="${dist.dir}/README.TXT" />
        
        <!-- Delete Lib folder -->
        <delete dir="${dist.dir}/lib/" />
        
        <echo level="info" message="---- Done" />
    </target>
```