Welcome to the WindowsIconCustomization wiki!

# How to Join
Please fork the repository and modify it, then submit a PR

# Figma File

Download from repo or click the link

https://www.figma.com/file/Au2ybJxECoYeh2mIgg9KFs/Untitled?type=design&node-id=0%3A1&mode=design&t=yyQzRPQifeJsz5WD-1

# How to Design?
File type icons indicate specific files or file formats.

<P> <img src=https://user-images.githubusercontent.com/6630660/251990071-118fc610-a959-4d88-a1d1-366bab37c8d9.png>  </P> 

Multicolor file type icons look best at 16, 48, and 96 pixel sizes in most Microsoft UIs.

These icons are available as SVGs and.webps. SVGs are vectors and are therefore more versatile and can be resized easily, but not all browsers support SVGs. PNGs have wider browser support but require many sizes to remain visually crisp.

https://fluent2.microsoft.design/iconography

# How to Create *.ico File?

1. Select what you want to export frame
<P> <img src=https://user-images.githubusercontent.com/6630660/251745910-0637fb1a-e674-44b3-acc6-31a7a281343d.png width=531.3 height=466.5>  </P>

2. We recommend you use greenfish icon editor to create *.ico file.It is open source and free You can download it from here 

http://greenfishsoftware.org/gfie.php#apage


3. Open png file in Gfie, click on add button to create other size resources
<P> <img src=https://user-images.githubusercontent.com/6630660/251746366-337f1902-d92d-43ab-87de-9d60555ad818.png width=490 height=340>  </P>

4. File>Save as...，in dialog，select the file type as *.ico

# How to Replace File Type Icons?

Download Types from https://ystr.github.io/types/

and do it as it said

# How to Replace Folder Icons？

In order to use this set of icons, you need to manually replace imageres.dll.mun and shell32.dll.mun

Their paths are 

`%systemroot%\system32\imageres.dll`

`%systemroot%\system32\Shell32.dll`


1. You need to manually take ownership of these files, and then obtain read, write and delete permissions

2. Copy it to the user folder to modify, replace the icon assets in the dll file. You can do this with software like Green Fish Icon Editor or Resources Hacker.

3. Note that if you are prompted that the target file is occupied, you must first start the command prompt or terminal, and then use the task manager to end the explorer.exe process - because this process occupies these files

4. You have to use command prompt or terminal to copy the file to the target location, replacing the previous file

- Green Fish Icon Editor
This is an open source application for editing icon files of various operating systems (convert png images to ico or icns or vice versa), and can also edit files containing icon resources. For example, Windows often embeds ico files in dll.

- Resources Hacker
This is a freeware to replace ico/bmp or other resources in dll or exe.