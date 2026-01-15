import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'dart:convert';

const AI_KEY = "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";
const NEWS_KEY = "2c2714bb811d4d85b105310f9b3d6f4f";
const WEATHER_KEY = "8be8d6b3f36045890a99166e0039570c";

void main() => runApp(KarmousAIApp());

class KarmousAIApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: ChatScreen(),
    );
  }
}

class ChatScreen extends StatefulWidget {
  @override
  State<ChatScreen> createState() => _ChatScreenState();
}

class _ChatScreenState extends State<ChatScreen> {
  final TextEditingController _controller = TextEditingController();
  List<Map<String, String>> messages = [];

  void addMessage(String sender, String text) {
    setState(() {
      messages.add({'sender': sender, 'text': text});
    });
  }

  Future<void> sendMessage(String msg) async {
    addMessage('🧑', msg);
    _controller.clear();

    try {
      final response = await http.post(
        Uri.parse('https://api.openai.com/v1/chat/completions'),
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer $AI_KEY',
        },
        body: jsonEncode({
          "model": "gpt-3.5-turbo",
          "messages": [{"role": "user", "content": msg}]
        }),
      );

      final data = jsonDecode(response.body);
      String answer = data['choices'][0]['message']['content'];
      addMessage('🤖', answer);
    } catch (e) {
      addMessage('⚠️', "حدث خطأ في الاتصال بالذكاء الاصطناعي");
    }
  }

  Future<void> getWeather() async {
    String? city = await showDialog<String>(
        context: context,
        builder: (_) {
          TextEditingController cityController = TextEditingController();
          return AlertDialog(
            title: Text('🌤️ الطقس'),
            content: TextField(controller: cityController, decoration: InputDecoration(hintText: "اكتب اسم المدينة")),
            actions: [
              TextButton(onPressed: () => Navigator.pop(context, cityController.text), child: Text('OK'))
            ],
          );
        });
    if (city == null || city.isEmpty) return;

    try {
      final response = await http.get(Uri.parse(
          'https://api.openweathermap.org/data/2.5/weather?q=$city&appid=$WEATHER_KEY&units=metric'));
      final data = jsonDecode(response.body);
      String weather = "درجة الحرارة في $city: ${data['main']['temp']}°C، ${data['weather'][0]['description']}";
      addMessage('🌦️', weather);
    } catch (e) {
      addMessage('⚠️', "حدث خطأ في جلب الطقس");
    }
  }

  Future<void> getNews() async {
    try {
      final response = await http.get(Uri.parse(
          'https://newsapi.org/v2/top-headlines?country=us&apiKey=$NEWS_KEY'));
      final data = jsonDecode(response.body);
      String headlines = (data['articles'] as List).take(3).map((a) => a['title']).join("\n");
      addMessage('📰', "أهم الأخبار:\n$headlines");
    } catch (e) {
      addMessage('⚠️', "حدث خطأ في جلب الأخبار");
    }
  }

  void showFeatures() {
    showModalBottomSheet(
        context: context,
        builder: (_) => Container(
              padding: EdgeInsets.all(10),
              height: 350,
              child: Column(
                children: [
                  FeatureButton(icon: Icons.cloud, label: '🌤️ الطقس', onTap: getWeather),
                  FeatureButton(icon: Icons.newspaper, label: '📰 الأخبار', onTap: getNews),
                  FeatureButton(icon: Icons.book, label: '📚 مراجعة الدروس', onTap: () => addMessage('📚', "يمكنك سؤال Karmous عن أي درس وسيعطيك ملخصًا أو أسئلة تدريبية")),
                  FeatureButton(icon: Icons.show_chart, label: '📈 تحليل Trading', onTap: () => addMessage('📈', "اكتب لي تحليل السوق أو نصيحة Trading وسيقوم Karmous بتحليلها")),
                  FeatureButton(icon: Icons.image, label: '🖼️ توليد الصور', onTap: () => addMessage('🖼️', "سيتم توليد الصورة هنا")),
                  FeatureButton(icon: Icons.filter_alt, label: '✨ تصفية الصور', onTap: () => addMessage('✨', "تطبيق فلتر على الصورة")),
                  FeatureButton(icon: Icons.search, label: '🔍 التفكير والبحث', onTap: () => addMessage('🔍', "ابدأ البحث والتفكير هنا")),
                ],
              ),
            ));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('KR', style: TextStyle(fontWeight: FontWeight.bold)),
        backgroundColor: Color(0xFF0f172a),
      ),
      backgroundColor: Color(0xFF1e293b),
      body: Column(
        children: [
          Expanded(
            child: ListView.builder(
              padding: EdgeInsets.all(10),
              itemCount: messages.length,
              itemBuilder: (_, i) {
                return Align(
                  alignment: messages[i]['sender'] == '🧑'
                      ? Alignment.centerRight
                      : Alignment.centerLeft,
                  child: Container(
                    margin: EdgeInsets.symmetric(vertical: 4),
                    padding: EdgeInsets.all(10),
                    decoration: BoxDecoration(
                        color: messages[i]['sender'] == '🧑'
                            ? Colors.blueAccent
                            : Colors.grey[800],
                        borderRadius: BorderRadius.circular(8)),
                    child: Text(
                      messages[i]['text'] ?? '',
                      style: TextStyle(color: Colors.white),
                    ),
                  ),
                );
              },
            ),
          ),
          Container(
            padding: EdgeInsets.symmetric(horizontal: 10, vertical: 5),
            color: Color(0xFF020617),
            child: Row(
              children: [
                IconButton(
                  icon: Icon(Icons.add, color: Colors.white),
                  onPressed: showFeatures,
                ),
                Expanded(
                  child: TextField(
                    controller: _controller,
                    style: TextStyle(color: Colors.white),
                    decoration: InputDecoration(
                        hintText: 'اكتب رسالتك...',
                        hintStyle: TextStyle(color: Colors.grey[400]),
                        filled: true,
                        fillColor: Color(0xFF111827),
                        border: OutlineInputBorder(
                          borderRadius: BorderRadius.circular(25),
                          borderSide: BorderSide.none,
                        )),
                  ),
                ),
                IconButton(
                    icon: Icon(Icons.send, color: Colors.greenAccent),
                    onPressed: () => sendMessage(_controller.text))
              ],
            ),
          )
        ],
      ),
    );
  }
}

class FeatureButton extends StatelessWidget {
  final IconData icon;
  final String label;
  final VoidCallback onTap;
  FeatureButton({required this.icon, required this.label, required this.onTap});

  @override
  Widget build(BuildContext context) {
    return ListTile(
      leading: Icon(icon, color: Colors.white),
      title: Text(label, style: TextStyle(color: Colors.white)),
      onTap: onTap,
    );
  }
}
