> [!WARNING]
> Due to how old the original project is, compilation currently works only in Microsoft Visual Studio 2010.
>
> Some users were able to get the project to build in modern Visual Studio, unfortunately, we haven't gotten to that stage yet.
>
> If you think you could work that out, absolutely feel free to PR your changes, you would be a real life-saver!

## Setup instructions

1) Download and Install Microsoft Visual Studio 2010
2) Unpack zipped dependencies

_Extract `src\HPL2\dependencies.zip` in place (meaning result should be `src\HPL2\dependencies\...`_

3) Open `src\HPL2\core\_HPL2_2010.vcxproj` in VS 2010
4) Switch the configuration from `Debug` to `Release`
5) Build the HPL2 project
6) Open `src\amnesia\src\game\Lux.vcxproj` in VS 2010
4) Switch the configuration from `Debug` to `Release`
5) Build the game

After all this, you should have your very own compiled version of the game! 🎉

> [!IMPORTANT]
> This method is clearly clunky and in need of refinement. Help is wanted on this one!