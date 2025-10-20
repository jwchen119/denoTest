# Flutter Android APK：螢幕亮度調整

## 初始化與安裝套件
```
flutter create brightness_control
cd brightness_control
flutter pub add screen_brightness
```

## 將 lib/main.dart 替換為
```dart
import 'package:flutter/material.dart';
import 'package:screen_brightness/screen_brightness.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    return const MaterialApp(home: BrightnessPage());
  }
}

class BrightnessPage extends StatefulWidget {
  const BrightnessPage({super.key});
  @override
  State<BrightnessPage> createState() => _BrightnessPageState();
}

class _BrightnessPageState extends State<BrightnessPage> {
  double _brightness = 0.5;
  bool _loading = true;

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final b = await ScreenBrightness().current;
    if (!mounted) return;
    setState(() {
      _brightness = b;
      _loading = false;
    });
  }

  Future<void> _set(double v) async {
    setState(() => _brightness = v);
    await ScreenBrightness().setScreenBrightness(v);
  }

  Future<void> _reset() async {
    await ScreenBrightness().resetScreenBrightness();
    await _load();
  }

  @override
  Widget build(BuildContext context) {
    if (_loading) {
      return const Scaffold(body: Center(child: CircularProgressIndicator()));
    }
    return Scaffold(
      appBar: AppBar(title: const Text('螢幕亮度')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Slider(
              min: 0,
              max: 1,
              value: _brightness.clamp(0.0, 1.0),
              onChanged: (v) { _set(v); },
            ),
            Text('${(_brightness * 100).round()}%'),
            const SizedBox(height: 16),
            ElevatedButton(onPressed: () { _reset(); }, child: const Text('重置為系統亮度')),
          ],
        ),
      ),
    );
  }
}
```

## 構建與檢查
```
flutter analyze
flutter build apk --release
```

輸出APK：build/app/outputs/flutter-apk/app-release.apk

說明：此範例調整的是應用程式內部亮度。
