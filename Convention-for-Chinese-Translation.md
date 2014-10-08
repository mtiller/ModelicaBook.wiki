# Purpose
This page aims to provide a discussion place for the convention/translation issues. The discussed issues will be put into a CONVENTION.md file that could be used as the source and the reference for the Chinese translation.

Uncertainties at the translation can also be discussed here.

# Workflow
The version at the https://github.com/DongpingXieTUD/ModelicaBook/tree/chinese-integration will be built and pushed to the S3 Bucket http://cnbook.s3-website-ap-northeast-1.amazonaws.com/cn/

# Responsibilities for chapters
* Basic Equations: Lionel Belmon
* Discrete: Dongping Xie

# Style Guide
## Escape Spaces
The RST constructs requires spaces before and after the word. But in Chinese language, no space should be used. The solution is to escape the space with a backslash:
`\ *重要*\ ` instead of ` *重要* `

# Translation Specific Terms

### solution trajectory
根轨迹? 解的轨迹？
* 个人认为根轨迹作为控制科学的专有名词，代表了方程的零点在参数变化下的轨迹。在本书内意思却是微分方程的解在时域上的轨迹。因此个人认为用解的轨迹更为准确。-Dongping

### Annotation Support
注释应用？注释支持？对注释的支持？
* 个人认为注释支持是比较确切的翻译，但是由于可能有歧义，比较罗嗦的**对注释的支持**也未尝不可。

### chattering
抖动？

### switched RLC Circuit
开关式RLC电源？


### equation section / algorithm section
等式段落？ / 算法段落？