****

**Learning Objective:** Create a quiz app using the Open Trivia Database API. 

They will learn how to: 

• Make API requests 
• Display quiz questions 
• Handle user interactions 
• Provide feedback on answers 
• How to apply for final project **Key Features of the Open Trivia Database API **


Here are the primary parameters used in our quiz app:

*   **amount**: The number of questions to retrieve.
*   **category**: The category of trivia questions (e.g., General Knowledge, Sports).
*   **difficulty**: The question difficulty (easy, medium, or hard).
*   **type**: The format of the question (multiple-choice or true/false).

**API Endpoint **

The primary endpoint for this activity is: **https://opentdb.com/api.php?amount=10&category=9&difficulty=easy&type=multiple** 

**API Response Format**

The response from the API includes a list of trivia questions. Each question object contains:

*   **question**: The question text.
*   **correct\_answer**: The correct answer.
*   **incorrect\_answers**: A list of incorrect answer options.

Here’s an example JSON response from the API:

{
  "results": [
    {
      "question": "What is the capital of France?",
      "correct_answer": "Paris",
      "incorrect_answers": ["Berlin", "London", "Rome"]
    },
    // More questions...
  ]
}

In the app, we parse this response to retrieve the questions, correct answers, and incorrect answers, then format them into options for users to select.

1.  **Create the API Service**
    *   Create a new file in lib/services/api\_service.dart.
    *   Implement a service to fetch questions from the Open Trivia Database API.
    *   Here’s a sample implementation:

```
import 'dart:convert';
import 'package:http/http.dart' as http;
import '../models/question.dart';

class ApiService {
  static Future<List<Question>> fetchQuestions() async {
    final response = await http.get(
      Uri.parse(
          'https://opentdb.com/api.php?amount=10&category=9&difficulty=easy&type=multiple'),
    );

    if (response.statusCode == 200) {
      final data = json.decode(response.body);
      List<Question> questions = (data['results'] as List)
          .map((questionData) => Question.fromJson(questionData))
          .toList();
      return questions;
    } else {
      throw Exception('Failed to load questions');
    }
  }
}
```

**Create a Model for Questions**
*   In lib/models/question.dart, define the Question model:

class Question {
  final String question;
  final List<String> options;
  final String correctAnswer;

  Question({
    required this.question,
    required this.options,
    required this.correctAnswer,
  });

  factory Question.fromJson(Map<String, dynamic> json) {
    // Decode options by combining incorrect answers with the correct answer and shuffling them.
    List<String> options = List<String>.from(json['incorrect_answers']);
    options.add(json['correct_answer']);
    options.shuffle();

    return Question(
      question: json['question'],
      options: options,
      correctAnswer: json['correct_answer'],
    );
  }
}

**Building the UI and Displaying Questions**

1.  **Set Up the Main Quiz Screen**
    *   Create a new file, lib/screens/quiz\_screen.dart.
    *   Define the QuizScreen widget to display questions.
2.  **Implement UI Components for Questions**
    *   Add a question text display, option buttons, and feedback text.
    *   Use ElevatedButton widgets for each answer option.
```
import 'package:flutter/material.dart';
import '../models/question.dart';
import '../services/api_service.dart';

class QuizScreen extends StatefulWidget {
  @override
  _QuizScreenState createState() => _QuizScreenState();
}

class _QuizScreenState extends State<QuizScreen> {
  List<Question> _questions = [];
  int _currentQuestionIndex = 0;
  int _score = 0;
  bool _loading = true;
  bool _answered = false;
  String _selectedAnswer = "";
  String _feedbackText = "";

  @override
  void initState() {
    super.initState();
    _loadQuestions();
  }

  Future<void> _loadQuestions() async {
    try {
      final questions = await ApiService.fetchQuestions();
      setState(() {
        _questions = questions;
        _loading = false;
      });
    } catch (e) {
      print(e);
      // Handle error appropriately
    }
  }

  void _submitAnswer(String selectedAnswer) {
    setState(() {
      _answered = true;
      _selectedAnswer = selectedAnswer;

      final correctAnswer = _questions[_currentQuestionIndex].correctAnswer;
      if (selectedAnswer == correctAnswer) {
        _score++;
        _feedbackText = "Correct! The answer is $correctAnswer.";
      } else {
        _feedbackText = "Incorrect. The correct answer is $correctAnswer.";
      }
    });
  }

  void _nextQuestion() {
    setState(() {
      _answered = false;
      _selectedAnswer = "";
      _feedbackText = "";
      _currentQuestionIndex++;
    });
  }

  Widget _buildOptionButton(String option) {
    return ElevatedButton(
      onPressed: _answered ? null : () => _submitAnswer(option),
      child: Text(option),
      style: ElevatedButton.styleFrom(primary: Colors.blue),
    );
  }

  @override
  Widget build(BuildContext context) {
    if (_loading) {
      return Scaffold(
        body: Center(child: CircularProgressIndicator()),
      );
    }

    if (_currentQuestionIndex >= _questions.length) {
      return Scaffold(
        body: Center(
          child:
              Text('Quiz Finished! Your Score: $_score/${_questions.length}'),
        ),
      );
    }

    final question = _questions[_currentQuestionIndex];

    return Scaffold(
      appBar: AppBar(title: Text('Quiz App')),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            Text(
              'Question ${_currentQuestionIndex + 1}/${_questions.length}',
              style: TextStyle(fontSize: 20),
            ),
            SizedBox(height: 16),
            Text(
              question.question,
              style: TextStyle(fontSize: 18),
            ),
            SizedBox(height: 16),
            ...question.options.map((option) => _buildOptionButton(option)),
            SizedBox(height: 20),
            if (_answered)
              Text(
                _feedbackText,
                style: TextStyle(
                  fontSize: 16,
                  color: _selectedAnswer == question.correctAnswer
                      ? Colors.green
                      : Colors.red,
                ),
              ),
            if (_answered)
              ElevatedButton(
                onPressed: _nextQuestion,
                child: Text('Next Question'),
              ),
          ],
        ),
      ),
    );
  }
}
```
**Main.dart file**
```
import 'package:flutter/material.dart';
import 'screens/quiz_screen.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Trivia Quiz App',
      theme: ThemeData(primarySwatch: Colors.blue),
      home: QuizScreen(),
    );
  }
}
```