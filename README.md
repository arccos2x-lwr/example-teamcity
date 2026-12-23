# Домашнее задание к занятию "`Teamcity`" - `Симаров Дмитрий`
__________

# Подготовка к выполнению

```
1. В Yandex Cloud создайте новый инстанс (4CPU4RAM) на основе образа jetbrains/teamcity-server.
2. Дождитесь запуска teamcity, выполните первоначальную настройку.
3. Создайте ещё один инстанс (2CPU4RAM) на основе образа jetbrains/teamcity-agent. Пропишите к нему переменную окружения SERVER_URL: "http://<teamcity_url>:8111".
4. Авторизуйте агент.
5. Сделайте fork репозитория.
6. Создайте VM (2CPU4RAM) и запустите playbook.
```

Созданы 3 ВМ, сделан fork (этот):

![Задание 0](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/00.png)

# Основная часть

## 1.	Создайте новый проект в teamcity на основе fork.

![Задание 1](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/01.png)

## 2.	Сделайте autodetect конфигурации.

![Задание 2](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/02.png)

## 3.	Сохраните необходимые шаги, запустите первую сборку master.

![Задание 3](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/03.png)

## 4.	Поменяйте условия сборки: если сборка по ветке master, то должен происходит mvn clean deploy, иначе mvn clean test.

![Задание 4](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/04.png)

## 5.	Для deploy будет необходимо загрузить settings.xml в набор конфигураций maven у teamcity, предварительно записав туда креды для подключения к nexus.

```
<settings xmlns="http://maven.apache.org/SETTINGS/1.2.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.2.0 http://maven.apache.org/xsd/settings-1.2.0.xsd">
    <servers>
        <server>
            <id>nexus</id>
            <username>admin</username>
            <password>admin123</password>
        </server>
    </servers>

    <mirrors>
        <mirror>
            <id>nexus-mirror</id>
            <mirrorOf>*</mirrorOf>
            <url>http://<мой-IP-Nexus>:8081/repository/maven-public/</url>
            <name>Nexus Public Mirror</name>
        </mirror>
    </mirrors>
</settings>
```

![Задание 5](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/05.png)

## 6.	В pom.xml необходимо поменять ссылки на репозиторий и nexus.

```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.netology</groupId>
    <artifactId>plaindoll</artifactId>
    <packaging>jar</packaging>
    <version>0.0.2</version>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>

    <!-- Добавляем репозитории Nexus -->
    <repositories>
        <repository>
            <id>nexus</id>
            <url>http://217.198.169.220:8081/repository/maven-public/</url>
        </repository>
    </repositories>

    <distributionManagement>
        <repository>
            <id>nexus</id>
            <url>http://217.198.169.220:8081/repository/maven-releases/</url>
        </repository>
        <snapshotRepository>
            <id>nexus</id>
            <url>http://217.198.169.220:8081/repository/maven-snapshots/</url>
        </snapshotRepository>
    </distributionManagement>

    <dependencies>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.2.4</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <mainClass>plaindoll.HelloPlayer</mainClass>
                                </transformer>
                            </transformers>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

## 7.	Запустите сборку по master, убедитесь, что всё прошло успешно и артефакт появился в nexus.

![Задание 7-1](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/07-01.png)

![Задание 7-2](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/07-02.png)

[Артефакт](http://217.198.169.220:8081/repository/maven-releases/org/netology/plaindoll/0.0.2/plaindoll-0.0.2.jar)

## 8.	Мигрируйте build configuration в репозиторий.

![Задание 8](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/08.png)

## 9.	Создайте отдельную ветку feature/add_reply в репозитории.

![Задание 9](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/09.png)

## 10.	Напишите новый метод для класса Welcomer: метод должен возвращать произвольную реплику, содержащую слово hunter.

![Задание 10](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/10.png)

## 11.	Дополните тест для нового метода на поиск слова hunter в новой реплике.

![Задание 11](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/11.png)

## 12.	Сделайте push всех изменений в новую ветку репозитория.

![Задание 12](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/12.png)

## 13.	Убедитесь, что сборка самостоятельно запустилась, тесты прошли успешно.

![Задание 13](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/13.png)

## 14.	Внесите изменения из произвольной ветки feature/add_reply в master через Merge.

![Задание 14](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/14.png)

## 15.	Убедитесь, что нет собранного артефакта в сборке по ветке master.

![Задание 15-1](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/15-01.png)

![Задание 15-2](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/15-02.png)

## 16.	Настройте конфигурацию так, чтобы она собирала .jar в артефакты сборки.

![Задание 16](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/16.png)

## 17.	Проведите повторную сборку мастера, убедитесь, что сбора прошла успешно и артефакты собраны.

![Задание 17-1](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/17-01.png)

![Задание 17-2](https://github.com/arccos2x-lwr/example-teamcity/blob/master/img/17-02.png)

## 18.	Проверьте, что конфигурация в репозитории содержит все настройки конфигурации из teamcity.

Сделано

## 19.	В ответе пришлите ссылку на репозиторий.

Сделано