# Pilot TV jako sterowanie Home Assistant (IR + ESPHome)

Prosty projekt, w ktorym pilot uniwersalny steruje nie tylko RTV, ale tez akcjami w Home Assistant.

> Szczegolowy opis projektu, cel, sprzet i przebieg prac:
> **[Pilot od telewizora jako centrum sterowania domem w HomeAssistant](https://smartnie.pl/roznosci/pilot-od-telewizora-jako-centrum-sterowania-domem-w-homeassistant/)**

ESP (AtomS3 Lite + modul IR M5Stack) odbiera kody IR, rozpoznaje pojedyncze i podwojne klikniecie, a potem wysyla event `esphome.ir_code_received` do Home Assistant.

## Co jest w repo

- `esp.yaml` - konfiguracja ESPHome dla odbioru IR i wysylania eventow do HA
- `automation.yaml` - przykladowa automatyzacja HA (sterowanie lampa Philips Hue Iris)

## Sprzet

- One For All URC7956 (pilot uniwersalny)
- AtomS3 Lite Dev Kit (ESP32-S3)
- M5Stack IR Unit (nadajnik/odbiornik IR)

## Jak to dziala

1. Pilot wysyla kod IR.
2. ESP wykrywa protokol (`NEC`, `RC5`, `RC6`), `address` i `command`.
3. Skrypt w `esp.yaml` rozpoznaje `single` lub `double` click.
4. ESP publikuje event do Home Assistant:

```yaml
event_type: esphome.ir_code_received
data:
  device: atom_remote_control
  protocol: NEC
  press_type: single
  address: 65280
  command: 61710
```

Na podstawie tych danych budujesz automatyzacje.

## Szybki start

1. Wgraj `esp.yaml` przez ESPHome (najpierw po USB).
2. Skopiuj `secrets.example.yaml` do `secrets.yaml` i wpisz swoje wartosci.
3. Ustaw swoje dane sieci i sekrety (`wifi_ssid`, `wifi_password`, klucze API/OTA).
4. Dodaj lub zaimportuj `automation.yaml` do Home Assistant.
5. W logach sprawdz kody z Twojego pilota i podmien `address` / `command` w automatyzacji.

## Przyklad automatyzacji

W dostarczonym `automation.yaml`:

- `single` klik przelacza lampe ON/OFF,
- `double` klik zmienia jasnosc w petli: `5% -> 25% -> 50% -> 75% -> 5%`.

## Uwagi

- Projekt dziala lokalnie, bez chmury.
- Modul IR M5Stack jest bardzo czuly (dziala nawet zza pleksi / z kata).
- Te same eventy mozna wykorzystac do rolet, scen, swiatel i innych akcji HA.
