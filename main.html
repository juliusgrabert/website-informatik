import React, { useState, useEffect } from 'react';
import { CheckCircle, XCircle, RefreshCw, Code } from 'lucide-react';

const InformatikQuiz = () => {
  const [currentQuestion, setCurrentQuestion] = useState(null);
  const [selectedAnswer, setSelectedAnswer] = useState(null);
  const [showResult, setShowResult] = useState(false);
  const [score, setScore] = useState(0);
  const [questionCount, setQuestionCount] = useState(0);

  const questions = [
    {
      code: `sum = 0
for i in range(1, 6):
    sum = sum + i
print(sum)`,
      correctAnswer: "15",
      wrongAnswers: ["10", "21", "6"],
      explanation: "Die Schleife addiert 1+2+3+4+5 = 15"
    },
    {
      code: `result = 1
for i in range(1, 5):
    result = result * i
print(result)`,
      correctAnswer: "24",
      wrongAnswers: ["120", "10", "5"],
      explanation: "Die Schleife berechnet 1*2*3*4 = 24 (Fakultät von 4)"
    },
    {
      code: `count = 0
for i in range(10):
    if i % 2 == 0:
        count += 1
print(count)`,
      correctAnswer: "5",
      wrongAnswers: ["4", "6", "10"],
      explanation: "Es gibt 5 gerade Zahlen von 0-9: 0, 2, 4, 6, 8"
    },
    {
      code: `x = 2
for i in range(3):
    x = x * 2
print(x)`,
      correctAnswer: "16",
      wrongAnswers: ["8", "32", "6"],
      explanation: "x startet bei 2, dann: 2*2=4, 4*2=8, 8*2=16"
    },
    {
      code: `total = 0
for i in range(1, 4):
    total = total + i * i
print(total)`,
      correctAnswer: "14",
      wrongAnswers: ["6", "9", "30"],
      explanation: "Die Schleife addiert 1²+2²+3² = 1+4+9 = 14"
    },
    {
      code: `result = 0
for i in [2, 4, 6, 8]:
    result = result + i
print(result)`,
      correctAnswer: "20",
      wrongAnswers: ["16", "24", "10"],
      explanation: "Die Schleife addiert 2+4+6+8 = 20"
    },
    {
      code: `n = 5
while n > 0:
    n = n - 2
print(n)`,
      correctAnswer: "-1",
      wrongAnswers: ["0", "1", "3"],
      explanation: "n wird: 5→3→1→-1, dann ist die Bedingung falsch"
    },
    {
      code: `sum = 0
for i in range(2, 8, 2):
    sum += i
print(sum)`,
      correctAnswer: "12",
      wrongAnswers: ["20", "8", "14"],
      explanation: "Die Schleife durchläuft 2, 4, 6: 2+4+6 = 12"
    }
  ];

  const generateQuestion = () => {
    const randomQuestion = questions[Math.floor(Math.random() * questions.length)];
    const allAnswers = [
      randomQuestion.correctAnswer,
      ...randomQuestion.wrongAnswers
    ];
    
    const shuffledAnswers = allAnswers.sort(() => Math.random() - 0.5);
    
    setCurrentQuestion({
      ...randomQuestion,
      answers: shuffledAnswers
    });
    setSelectedAnswer(null);
    setShowResult(false);
  };

  useEffect(() => {
    generateQuestion();
  }, []);

  const handleAnswerClick = (answer) => {
    if (showResult) return;
    
    setSelectedAnswer(answer);
    setShowResult(true);
    setQuestionCount(questionCount + 1);
    
    if (answer === currentQuestion.correctAnswer) {
      setScore(score + 1);
    }
  };

  const handleNextQuestion = () => {
    generateQuestion();
  };

  const getButtonStyle = (answer) => {
    if (!showResult) {
      return 'bg-white hover:bg-purple-50 border-2 border-gray-300 hover:border-purple-400';
    }
    
    if (answer === currentQuestion.correctAnswer) {
      return 'bg-green-100 border-2 border-green-500';
    }
    
    if (answer === selectedAnswer && answer !== currentQuestion.correctAnswer) {
      return 'bg-red-100 border-2 border-red-500';
    }
    
    return 'bg-gray-100 border-2 border-gray-300';
  };

  if (!currentQuestion) return null;

  return (
    <div className="min-h-screen bg-gradient-to-br from-purple-50 to-pink-100 p-6">
      <div className="max-w-3xl mx-auto">
        <div className="bg-white rounded-2xl shadow-xl p-8">
          <div className="text-center mb-8">
            <div className="flex items-center justify-center gap-3 mb-2">
              <Code className="text-purple-600" size={36} />
              <h1 className="text-3xl font-bold text-gray-800">
                Code-Analyse Quiz
              </h1>
            </div>
            <p className="text-gray-600">Informatik Leistungskurs Klasse 12</p>
          </div>

          <div className="bg-purple-50 rounded-lg p-4 mb-6">
            <div className="flex justify-between items-center text-sm text-gray-700">
              <span>Frage {questionCount + 1}</span>
              <span className="font-semibold">
                Punktzahl: {score} / {questionCount}
                {questionCount > 0 && ` (${Math.round((score/questionCount)*100)}%)`}
              </span>
            </div>
          </div>

          <div className="mb-8">
            <h2 className="text-xl font-semibold text-gray-700 mb-4">
              Was gibt dieser Code aus?
            </h2>
            <div className="bg-gray-900 rounded-lg p-6 overflow-x-auto">
              <pre className="text-green-400 font-mono text-base leading-relaxed">
                {currentQuestion.code}
              </pre>
            </div>
          </div>

          <div className="space-y-4 mb-8">
            {currentQuestion.answers.map((answer, index) => (
              <button
                key={index}
                onClick={() => handleAnswerClick(answer)}
                disabled={showResult}
                className={`w-full p-5 rounded-lg transition-all duration-200 text-center text-2xl font-bold ${getButtonStyle(answer)} ${!showResult ? 'cursor-pointer transform hover:scale-102' : 'cursor-default'}`}
              >
                <div className="flex items-center justify-center gap-4">
                  <span className="font-mono">{answer}</span>
                  {showResult && answer === currentQuestion.correctAnswer && (
                    <CheckCircle className="text-green-600" size={28} />
                  )}
                  {showResult && answer === selectedAnswer && answer !== currentQuestion.correctAnswer && (
                    <XCircle className="text-red-600" size={28} />
                  )}
                </div>
              </button>
            ))}
          </div>

          {showResult && (
            <div className={`rounded-lg p-6 mb-6 ${selectedAnswer === currentQuestion.correctAnswer ? 'bg-green-50 border-2 border-green-300' : 'bg-red-50 border-2 border-red-300'}`}>
              <p className="text-lg font-semibold mb-2">
                {selectedAnswer === currentQuestion.correctAnswer ? '✓ Richtig!' : '✗ Leider falsch'}
              </p>
              <p className="text-gray-700">
                <span className="font-bold">Korrekte Ausgabe:</span> {currentQuestion.correctAnswer}
              </p>
              <p className="text-gray-600 mt-2 text-sm">
                {currentQuestion.explanation}
              </p>
            </div>
          )}

          {showResult && (
            <button
              onClick={handleNextQuestion}
              className="w-full bg-purple-600 hover:bg-purple-700 text-white font-semibold py-4 rounded-lg transition-colors duration-200 flex items-center justify-center gap-2"
            >
              <RefreshCw size={20} />
              Nächste Frage
            </button>
          )}
        </div>
      </div>
    </div>
  );
};

export default InformatikQuiz;
