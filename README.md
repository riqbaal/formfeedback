import 'package:flutter/material.dart';

void main() {
runApp(const FormFeedbackApp());
}

class FormFeedbackApp extends StatelessWidget {
const FormFeedbackApp({super.key});

@override
Widget build(BuildContext context) {
return MaterialApp(
title: 'Form Feedback App',
theme: ThemeData(primarySwatch: Colors.blue),
home: const FeedbackFormPage(),
debugShowCheckedModeBanner: false,
);
}
}

// ====================== HALAMAN 1 ======================
class FeedbackFormPage extends StatefulWidget {
const FeedbackFormPage({super.key});

@override
State<FeedbackFormPage> createState() => _FeedbackFormPageState();
}

class _FeedbackFormPageState extends State<FeedbackFormPage> {
final TextEditingController _nameController = TextEditingController();
final TextEditingController _commentController = TextEditingController();
int _rating = 1;

void _submitFeedback() {
String name = _nameController.text;
String comment = _commentController.text;

    if (name.isEmpty || comment.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Semua field harus diisi!')),
      );
      return;
    }

    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => FeedbackResultPage(
          name: name,
          comment: comment,
          rating: _rating,
        ),
      ),
    );
}

@override
Widget build(BuildContext context) {
return Scaffold(
appBar: AppBar(
title: const Text('Formulir Feedback'),
centerTitle: true,
),
body: Padding(
padding: const EdgeInsets.all(16),
child: ListView(
children: [
const Text('Nama:', style: TextStyle(fontWeight: FontWeight.bold)),
TextField(
controller: _nameController,
decoration: const InputDecoration(
hintText: 'Masukkan nama Anda',
),
),
const SizedBox(height: 16),
const Text('Komentar:',
style: TextStyle(fontWeight: FontWeight.bold)),
TextField(
controller: _commentController,
maxLines: 3,
decoration: const InputDecoration(
hintText: 'Masukkan komentar Anda',
),
),
const SizedBox(height: 16),
const Text('Rating (1–5):',
style: TextStyle(fontWeight: FontWeight.bold)),
DropdownButton<int>(
value: _rating,
items: List.generate(
5,
(index) => DropdownMenuItem(
value: index + 1,
child: Text('${index + 1}'),
),
),
onChanged: (value) {
setState(() {
_rating = value!;
});
},
),
const SizedBox(height: 24),
ElevatedButton(
onPressed: _submitFeedback,
style: ElevatedButton.styleFrom(
minimumSize: const Size(double.infinity, 50),
),
child: const Text('Kirim Feedback'),
),
],
),
),
);
}
}

// ====================== HALAMAN 2 ======================
class FeedbackResultPage extends StatelessWidget {
final String name;
final String comment;
final int rating;

const FeedbackResultPage({
super.key,
required this.name,
required this.comment,
required this.rating,
});

@override
Widget build(BuildContext context) {
return Scaffold(
appBar: AppBar(
title: const Text('Hasil Feedback'),
centerTitle: true,
),
body: Padding(
padding: const EdgeInsets.all(20),
child: Card(
elevation: 5,
shape:
RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
child: Padding(
padding: const EdgeInsets.all(16),
child: Column(
crossAxisAlignment: CrossAxisAlignment.start,
children: [
Text('Nama: $name', style: const TextStyle(fontSize: 18)),
const SizedBox(height: 10),
Text('Komentar: $comment',
style: const TextStyle(fontSize: 18)),
const SizedBox(height: 10),
Text('Rating: $rating / 5',
style: const TextStyle(fontSize: 18)),
const SizedBox(height: 30),
Center(
child: ElevatedButton(
onPressed: () => Navigator.pop(context),
child: const Text('Kembali'),
),
),
],
),
),
),
),
);
}
}
