# Buildroot Build System

Buildroot is a set of Makefiles and patches that simplifies and automates the process of building a complete and bootable Linux environment for an embedded system while using cross-compilation to allow building for multiple target platforms on a single Linux-based development system.

Below is the step-by-step procedure to add a simple package, hello world to buildroot and execute on the intended target.

1. Firstly, create a folder that contains the source file, header files, and their respective make file.
   The below link directs to a test package which has a simple helloWorld program.
    
    https://github.com/cu-ecen-aeld/ecen5013-hello-world

2. Create a git commit of these file changes and push it to the respective repository.

3. Now, switch to buildroot sources repository and create a package named “ecen5013-hello-world” in the package directory. Below link showcases the 
   same.
   https://github.com/cu-ecen-aeld/buildroot-external/tree/ecen5013-hello-world/base_external/package/ecen5013-hello-world 

4. Inside the ecen5013-hello-world folder create two files namely Config.in and aesd-hello-world.mk. Note, the package name in Config.in, 
   BR2_PACKAGE_ECEN5013_HELLO_WORLD here, must be synchronous with that of the respective folder, ecen5013-hello-world in this case, for proper 
   functionality. Here we utilize underscore in place of hyphen in make variables since C recognizes only underscore for identifier names.
   For more information refer below link:
    
   https://buildroot.org/downloads/manual/manual.html#adding-packages

5. Then, inside the ecen5013-hello-world.mk file, we provide the git commit id which we had created in step 2. 

   https://github.com/cu-ecen-aeld/buildroot-external/blob/ecen5013-hello-world/base_external/package/ecen5013-hello-world/ecen5013-hello-world.mk 

   In this file, we write commands which access the sources provided in git commit, build it (line 14 in above link which triggers MAKE) and the path 
   where the generated binaries need to be in the build system. (Line 18 in above link which triggers INSTALL).

   Note, here the ECEN5013_HELLO_WORLD_BUILD_CMDS environment variables defined must be synchronous with that of aesd-hello-world folder/package name.

6. Since a new package was added, this needs to be built as part of buildroot and thus it must be added to Config.in file inside base_external folder 
   as shown in the link below.

  https://github.com/cu-ecen-aeld/buildroot-external/blob/ecen5013-hello-world/base_external/Config.in 

7. Now, since an external package needs to be added, we must enable it in buildroot. Go to the buildroot directory and trigger the “make menuconfig” 
   command. In this menu choose external options and then enable aesd-hello-world package using “space bar”. Then save the changes by navigating to the 
   save button. The screenshot below illustrates this. 

![image](https://user-images.githubusercontent.com/89742057/165137438-70dcdc14-1f64-4f08-8af7-dd29c92ebaf9.png)

8. Now, execute save-config.sh script which shall save our local .config file contents to base_external/configs/xyz_defconfig file. Note, this script’s 
   role is only to make the contents of our .config visible to others, this has no effect whatsoever on build system. This script comes handy during 
   clean build, since this already contains the configuration.

9. Then, execute the build.sh script to build the new package added and make it a part of output rootfs

10. In order to verify if the newly added package was built, check for the package name in the path buildroot/output/target

11. By following the above-mentioned steps, we can add a new package via buildroot build system.


# Yocto Build System

The Yocto project is an open-source collaboration project that provides templates, tools, and methods to help you create custom Linux-based systems for embedded products regardless of the hardware architecture.

Below is the step-by-step procedure to add a simple package, hello world to Yocto and execute on the intended target:

1. After cloning the Yocto sources from the open-source, in order to create a new layer using Yocto we need to set the environment. Usually, we create 
   a custom layer into which we add all relevant multiple recipes, which are built as part of this custom layer. This avoids the creation of a new 
   layer for each recipe.

2. Enter the poky directory and execute the “source oe-init-build-env” command in order to set the environment for bitbake utility.

3. Now, to create the layer and its necessary files within that layer execute the below command from the root (base folder) of Yocto sources.
 ```bash
   $ bitbake-layers create-layers meta-ecen5013
 ```
4. Now, add this newly created layer i.e., meta-ecen5013 into bblayer.conf file by executing the below command from the root of Yocto sources.
 
 ```bash
   $ bitbake-layers add-layer meta-ecen5013
 ```
5. In order to verify if our meta-ecen5013 was successfully added to bblayer.conf we can execute.
 
  Below screenshot showcases the commands mentioned in previous step at work:

![image](https://user-images.githubusercontent.com/89742057/165138667-822c59fe-e158-4c83-a3ba-16b33cc47334.png)

6. After successful creation of meta-ecen5013 by following previous steps, the directory structure of meta-ecen5013 should look something like below screenshot.

![image](https://user-images.githubusercontent.com/89742057/165138767-8eccd9f2-75a1-4091-8669-eb1bdfca06c5.png)

7. Now, we can rename the recipes-example folder, example folder, and example_0.1.bb file with more relevant names like the recipes-ecen5013 folder, 
   ecen-5013-hello-world, and ecen-5013-hello-world_1.0.bb file. This reflects well on the task of our package. We can utilize devtool for advanced 
   features like adding, modifying, and testing multiple recipes. The below link provides information on devtool.

   https://docs.yoctoproject.org/ref-manual/devtool-reference.html

8. Now, we can add sources for our package i.e., layer either by directly adding the source files into the example (hello) folder or by providing the 
   git commit of sources present in another repository. This can be achieved by SRC_URI entry in ecen-5013-hello-world_1.0.bb file of meta-ecen5013.

   https://github.com/cu-ecen-aeld/ecen5013-yocto/blob/ecen5013-hello-world/meta-ecen5013/recipes-ecen5013/ecen5013-hello-world/ecen5013-hello- 
   world_git.bb  

   For example, here we shall add main.c by creating a files folder inside recipes-ecen5013/ecen5013-hello-world/ folder. The below screenshot 
   showcases the simple code:
  
   ![image](https://user-images.githubusercontent.com/89742057/165139605-bb10d727-e5ed-4a4a-8f75-af68de50eab5.png)


9. Inside hello_0.1.bb file we provide three important inputs:

    i.	  The license binding the package.
    ii.	  The location of sources using SRC_URI.
    iii.  The compilation command for sources either directly using command or makefile
    iv.	  The installation path of generated binaries.
  
  Below screenshot showcases the bb file contents for reference:
 
![image](https://user-images.githubusercontent.com/89742057/165139869-cfd1b150-d32a-4050-b4ae-a794ebe3cf47.png)

10. Now in order to set the target type and add the meta-ecen5013 package to the build, we need to add IMAGE_INSTALL. We need to add the below 
    screenshot contents into core-image-ecen5013.bb file. This file needs to be created inside the images folder. All in all, the final folder 
    structure should resemble the next screenshot.

   ![image](https://user-images.githubusercontent.com/89742057/165140044-da6552ce-a020-4ed0-a931-46901c818b17.png)

   For further information, refer to the below link:
  
   https://github.com/cu-ecen-aeld/ecen5013-yocto/blob/ecen5013-hello-world/meta-ecen5013/recipes-ecen5013/images/core-image-ecen5013.bb 

   Below screenshot showcases the directory structure of meta-ecen5013 post these steps:

    
   ![image](https://user-images.githubusercontent.com/89742057/165140287-7fad676b-2e6c-4fe3-b4e5-8f0339e7f257.png)


11. Finally, we must trigger the build in order to build the newly added layer and make it a part of our output rootfs. Execute the below command from 
    Yocto base folder.  
    ```bash
      $ bitbake core-image-ecen5013
    ```
![image](https://user-images.githubusercontent.com/89742057/165140537-f55ea563-2b57-45b3-a11a-c35fbea9bcb9.png)


12. In order to verify whether the newly added was built, go to the WORKDIR, whose path is mentioned below, and seek your package name.
    build/tmp/work/qemuarm64-poky-linux/core-image-ecen5013/1.0-r0/rootfs 

# Comparison between Buildroot and Yocto build system


  
| Sr.No |                               |     Buildroot      | Yocto          |
| ---------------- | ---------------    | ---------------- | ---------------- |
|  1    |Setting Target configuration    |  cd  buildroot/ | cd meta-ecen5013/recipes-ecen5013/images|
|       |                                |   make menuconfig     |      add/edit core-image-ecen5013.bb |
|  2    |  Build Target image            |  make -c buildroot defconfig | bitbake core-image-ecen5013 |
|  3    |External Recipe/package files location  |  ex.  example.mk |   ex. example-config_0.1.bb |
|       |                                | path: base_external/package/|  path: meta-layer/recipe-example/examples/|
|  4    | Builtin Recipe/package location               | path: buildroot/package/    | path: poky/ |   
|  5    | Rootfs path / work directory |  buildroot/output/target/   |   build/tmp/work/qemuarm64-poky-linux/core-image-ecen5013/1.0-r0/rootfs|

 
