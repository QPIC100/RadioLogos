<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<addons>
    <addon id="plugin.audio.arabicradio" name="Arabic Radio" version="2.8.3" provider-name="QPIC100">
        <requires>
            <import addon="xbmc.python" version="3.0.0"/>
            <import addon="script.module.inputstreamhelper" optional="true"/>
        </requires>
        <extension point="xbmc.python.pluginsource" library="default.py">
            <provides>audio</provides>
        </extension>
        <extension point="xbmc.addon.metadata">
            <summary lang="en_GB">Egyptian and Arab Live Radio</summary>
            <description lang="en_GB">Stream Egyptian and Arab radio stations directly in Kodi with auto-colored titles.</description>
            <platform>all</platform>
            <assets>
                <icon>icon.png</icon>
                <fanart>fanart.jpg</fanart>
            </assets>
        </extension>
    </addon>
    <addon id="repository.qpic100" name="QPIC100 Arabic Radio Repository" version="1.0.0" provider-name="QPIC100">
        <extension point="xbmc.addon.repository" name="QPIC100 Repository">
            <dir>
                <info compressed="false">https://githubusercontent.com</info>
                <checksum>https://githubusercontent.com</checksum>
                <datadir zip="true">https://githubusercontent.com</datadir>
            </dir>
        </extension>
        <extension point="xbmc.addon.metadata">
            <summary>QPIC100 Kodi Repository</summary>
            <platform>all</platform>
        </extension>
    </addon>
</addons>
