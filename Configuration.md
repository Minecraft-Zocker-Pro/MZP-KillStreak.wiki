<h3>Configuration</h3>

    config:
      version: 0.0.1
      setup: true
    killstreak:
      quit:
        reset: true
      anti:
        grind:
          enabled: true
          amount: 3
          notify:
            message: true
            sound: true
          timeout:
            end: 180
            warn:
            - 1
            - 2
            - 3
            - 4
            - 5
            - 10
            - 25
            - 60
            - 120
            notify:
              chat: false
              actionbar: true
              sound: true
      progress:
        '5':
          kill:
            notify: NOTIFY_PLAYER
            message: ''
            reward:
              '0':
                type: Item
                chance: 100.0
                value: |
                  rO0ABXcEAAAAAXNyABpvcmcuYnVra2l0LnV0aWwuaW8uV3JhcHBlcvJQR+zxEm8FAgABTAADbWFw
                  dAAPTGphdmEvdXRpbC9NYXA7eHBzcgA1Y29tLmdvb2dsZS5jb21tb24uY29sbGVjdC5JbW11dGFi
                  bGVNYXAkU2VyaWFsaXplZEZvcm0AAAAAAAAAAAIAAlsABGtleXN0ABNbTGphdmEvbGFuZy9PYmpl
                  Y3Q7WwAGdmFsdWVzcQB+AAR4cHVyABNbTGphdmEubGFuZy5PYmplY3Q7kM5YnxBzKWwCAAB4cAAA
                  AAR0AAI9PXQAAXZ0AAR0eXBldAAEbWV0YXVxAH4ABgAAAAR0AB5vcmcuYnVra2l0LmludmVudG9y
                  eS5JdGVtU3RhY2tzcgARamF2YS5sYW5nLkludGVnZXIS4qCk94GHOAIAAUkABXZhbHVleHIAEGph
                  dmEubGFuZy5OdW1iZXKGrJUdC5TgiwIAAHhwAAAKGnQABlBPVElPTnNxAH4AAHNxAH4AA3VxAH4A
                  BgAAAAdxAH4ACHQACW1ldGEtdHlwZXQADGRpc3BsYXktbmFtZXQABGxvcmV0AAlJdGVtRmxhZ3N0
                  AAtwb3Rpb24tdHlwZXQADmN1c3RvbS1lZmZlY3RzdXEAfgAGAAAAB3QACEl0ZW1NZXRhcQB+ABF0
                  ADJ7InRleHQiOiJSZXNpc3RhbmNlIEkgUG90aW9uIiwiY29sb3IiOiJkYXJrX2JsdWUifXNyADZj
                  b20uZ29vZ2xlLmNvbW1vbi5jb2xsZWN0LkltbXV0YWJsZUxpc3QkU2VyaWFsaXplZEZvcm0AAAAA
                  AAAAAAIAAVsACGVsZW1lbnRzcQB+AAR4cHVxAH4ABgAAAAF0AC17InRleHQiOiJSZXNpc3RhbmNl
                  IEkgKDE6MDApIiwiY29sb3IiOiJncmF5In1zcgATamF2YS51dGlsLkFycmF5TGlzdHiB0h2Zx2Gd
                  AwABSQAEc2l6ZXhwAAAAAXcEAAAAAXQAE0hJREVfUE9USU9OX0VGRkVDVFN4dAAPbWluZWNyYWZ0
                  OndhdGVyc3EAfgAedXEAfgAGAAAAAXNxAH4AAHNxAH4AA3VxAH4ABgAAAAdxAH4ACHQABmVmZmVj
                  dHQACGR1cmF0aW9udAAJYW1wbGlmaWVydAAHYW1iaWVudHQADWhhcy1wYXJ0aWNsZXN0AAhoYXMt
                  aWNvbnVxAH4ABgAAAAd0AAxQb3Rpb25FZmZlY3RzcQB+AA4AAAALc3EAfgAOAAAEsHNxAH4ADgAA
                  AABzcgARamF2YS5sYW5nLkJvb2xlYW7NIHKA1Zz67gIAAVoABXZhbHVleHAAc3EAfgA2AXEAfgA4
          death:
            notify: NOTIFY_NONE
            message: ''