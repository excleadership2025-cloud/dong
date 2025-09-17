<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <title>팀장 리더십 자가진단</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://cdn.jsdelivr.net" />
  <style>
    @import url('https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css');
    :root {
      --primary-bg: #f8f9fa;
      --secondary-bg: #ffffff;
      --primary-text: #212529;
      --secondary-text: #495057;
      --accent-color: #007bff;
      --accent-hover: #0056b3;
      --border-color: #dee2e6;
    }
    html, body {
      height: 100%;
      background-color: var(--primary-bg);
    }
    body {
      font-family: 'Pretendard', system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      color: var(--primary-text);
    }
    .wrap {
      max-width: 800px;
      margin: 0 auto;
      padding: 24px;
    }
    .card {
      background: var(--secondary-bg);
      border: 1px solid var(--border-color);
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 4px 12px rgba(0,0,0,.08);
    }
    .btn {
      border-radius: 10px;
      font-weight: 700;
      transition: background-color 0.2s, transform 0.2s;
      padding: 12px 24px;
    }
    .btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }
    .btn-primary {
      background: var(--accent-color);
      color: #fff;
    }
    .btn-primary:hover:not(:disabled) {
      background: var(--accent-hover);
      transform: translateY(-2px);
    }
    .progress-bar {
      transition: width 0.3s ease-in-out;
    }
    .fade-in {
      animation: fadeIn 0.5s ease-in-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(10px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
  <script src="https://unpkg.com/react@18/umd/react.development.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js" crossorigin></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    const { useState, useEffect, useRef } = React;

    // 기획안 기반 진단 데이터
    const diagnosisData = [
      {
        category: "업무파악 및 방향제시",
        icon: "fa-solid fa-compass",
        questions: [
          "나는 우리 팀의 미션과 비전을 명확히 이해하고 팀원들에게 효과적으로 공유한다.",
          "나는 내/외부 환경 분석(시장, 경쟁사, 내부자원 등)을 통해 우리 팀의 업무 방향을 설정한다.",
          "나는 팀원들이 자신의 업무가 팀의 목표와 어떻게 연결되는지 이해하도록 돕는다.",
          "나는 팀의 업무 우선순위를 명확하게 설정하고, 변경될 경우 신속하게 공유한다.",
        ]
      },
      {
        category: "도전적 목표설정",
        icon: "fa-solid fa-bullseye",
        questions: [
          "나는 팀의 핵심 성공 요인(CSF)과 성과 지표(KPI)를 명확하게 설정한다.",
          "나는 팀원들과 함께 도전적이면서도 달성 가능한 구체적인 목표(SMART 원칙 등)를 설정한다.",
          "나는 목표 달성을 위한 구체적인 실행 계획을 수립하도록 지원한다.",
          "나는 설정된 목표가 상위 조직의 목표와 잘 연계되도록 한다.",
        ]
      },
      {
        category: "팀원 역량개발",
        icon: "fa-solid fa-seedling",
        questions: [
          "나는 팀원 개개인의 강점과 개선점을 정확히 파악하고 있다.",
          "나는 팀원의 역량개발을 위해 구체적인 계획(IDP) 수립을 지원하고 정기적으로 점검한다.",
          "나는 팀원의 성장을 위해 코칭, 멘토링, 피드백을 적극적으로 제공한다.",
          "나는 팀원의 성장에 도움이 되는 도전적인 업무 기회나 교육을 제공하기 위해 노력한다.",
        ]
      },
      {
        category: "합리적 의사결정",
        icon: "fa-solid fa-scale-balanced",
        questions: [
          "나는 중요한 의사결정 시, 다양한 대안을 탐색하고 각각의 장단점을 분석한다.",
          "나는 데이터와 객관적인 근거를 기반으로 의사결정을 내리려고 노력한다.",
          "나는 의사결정 과정에서 팀원들의 의견을 적극적으로 청취하고 반영한다.",
          "나는 결정된 사항에 대해서는 그 배경과 이유를 팀원들에게 명확하게 설명한다.",
        ]
      },
      {
        category: "팀내 협력추구",
        icon: "fa-solid fa-handshake-simple",
        questions: [
          "나는 팀원들의 역할과 책임(R&R)을 명확하게 설정하여 공유한다.",
          "나는 팀원들 간의 정보 공유와 원활한 소통이 이루어지도록 환경을 조성한다.",
          "나는 팀 내에서 갈등이 발생했을 때, 이를 긍정적으로 해결하기 위해 중재하고 노력한다.",
          "나는 팀의 공동 목표 달성을 위해 팀원들의 협력을 적극적으로 장려한다.",
        ]
      },
      {
        category: "팀간 시너지창출",
        icon: "fa-solid fa-people-group",
        questions: [
          "나는 다른 팀과의 협업 기회를 적극적으로 모색하고 추진한다.",
          "나는 다른 팀과 공동의 목표를 설정하고 이를 달성하기 위해 노력한다.",
          "나는 우리 팀의 업무와 정보를 관련 부서에 투명하게 공유하여 협업을 촉진한다.",
          "나는 부서 간 이기주의를 경계하고, 회사 전체의 관점에서 시너지를 추구한다.",
        ]
      },
      {
        category: "종합적 상황분석",
        icon: "fa-solid fa-magnifying-glass-chart",
        questions: [
          "나는 업무 수행 과정에서 발생할 수 있는 리스크를 사전에 파악하고 대비책을 마련한다.",
          "나는 문제 발생 시, 현상 너머의 근본적인 원인을 파악하여 해결하고자 노력한다.",
          "나는 다양한 정보를 종합하여 현재 상황을 객관적으로 분석하고 예측한다.",
          "나는 1:1 면담 등을 통해 팀원 개개인의 업무 상황과 컨디션을 주기적으로 파악한다.",
        ]
      },
      {
        category: "성과 평가 스킬",
        icon: "fa-solid fa-chart-line",
        questions: [
          "나는 객관적인 데이터와 사실에 기반하여 공정하게 성과를 평가한다.",
          "나는 평가 결과에 대해 팀원이 수긍할 수 있도록 명확한 근거를 제시하며 피드백한다.",
          "나는 평가 결과의 신뢰성을 높이기 위해 팀원과 꾸준히 소통하고 과정을 기록한다.",
          "나는 1:1 면담 시, 평가 피드백을 통해 팀원의 성장을 지원하는 데 초점을 맞춘다.",
        ]
      },
      {
        category: "성장동기부여",
        icon: "fa-solid fa-lightbulb",
        questions: [
          "나는 팀원 개개인의 업무 동기가 무엇인지 파악하고 이를 존중하려고 노력한다.",
          "나는 팀원의 작은 성공도 인정하고 칭찬하며 성취감을 느끼도록 돕는다.",
          "나는 팀원의 커리어 목표에 관심을 갖고, 성장할 수 있도록 지원한다.",
          "나는 GROW 모델 등 코칭 기법을 활용하여 팀원이 스스로 성장하도록 돕는다.",
        ]
      },
    ];
    
    // 레이더 차트 컴포넌트
    function RadarChart({ scores }) {
      const chartRef = useRef(null);

      useEffect(() => {
        if (!chartRef.current) return;
        const ctx = chartRef.current.getContext('2d');
        const chart = new Chart(ctx, {
          type: 'radar',
          data: {
            labels: diagnosisData.map(d => d.category),
            datasets: [{
              label: '나의 리더십 역량',
              data: scores,
              backgroundColor: 'rgba(0, 123, 255, 0.2)',
              borderColor: 'rgba(0, 123, 255, 1)',
              borderWidth: 2,
              pointBackgroundColor: 'rgba(0, 123, 255, 1)',
              pointBorderColor: '#fff',
              pointHoverBackgroundColor: '#fff',
              pointHoverBorderColor: 'rgba(0, 123, 255, 1)'
            }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            scales: {
              r: {
                min: 0,
                max: 5,
                ticks: {
                  stepSize: 1,
                  backdropColor: 'transparent',
                  color: '#6c757d'
                },
                pointLabels: {
                  font: {
                    size: 13,
                    weight: 'bold',
                  },
                  color: var(--primary-text)
                },
                grid: {
                  color: var(--border-color)
                },
                angleLines: {
                  color: var(--border-color)
                }
              }
            },
            plugins: {
              legend: {
                position: 'top',
                labels: {
                    font: {
                        size: 14
                    }
                }
              }
            }
          }
        });

        return () => chart.destroy();
      }, [scores]);

      return <canvas ref={chartRef} style={{ width: '100%', height: '100%' }} />;
    }

    // 메인 앱 컴포넌트
    function App() {
      const [step, setStep] = useState('start'); // start, diagnosis, result
      const [currentCategoryIndex, setCurrentCategoryIndex] = useState(0);
      const [answers, setAnswers] = useState({});
      const [scores, setScores] = useState([]);

      const totalQuestions = diagnosisData.flatMap(d => d.questions).length;
      const answeredQuestions = Object.keys(answers).length;
      const progress = totalQuestions > 0 ? (answeredQuestions / totalQuestions) * 100 : 0;
      
      const handleAnswer = (question, score) => {
        setAnswers(prev => ({ ...prev, [question]: score }));
      };
      
      const handleNext = () => {
        if (currentCategoryIndex < diagnosisData.length - 1) {
          setCurrentCategoryIndex(prev => prev + 1);
        }
      };

      const handlePrev = () => {
        if (currentCategoryIndex > 0) {
          setCurrentCategoryIndex(prev => prev - 1);
        }
      };

      const handleSubmit = () => {
        const calculatedScores = diagnosisData.map(categoryData => {
            const categoryQuestions = categoryData.questions;
            const totalScore = categoryQuestions.reduce((sum, q) => sum + (answers[q] || 0), 0);
            return (totalScore / categoryQuestions.length).toFixed(2);
        });
        setScores(calculatedScores);
        setStep('result');
      };
      
      const handleRestart = () => {
        setStep('start');
        setCurrentCategoryIndex(0);
        setAnswers({});
        setScores([]);
      }

      const currentCategory = diagnosisData[currentCategoryIndex];

      return (
        <div className="wrap my-10">
          {step === 'start' && (
            <div className="card text-center fade-in">
              <h1 className="text-3xl font-bold mb-2">팀장 리더십 자가진단</h1>
              <p className="text-lg text-gray-600 mb-6">
                동아쏘시오그룹의 리더십 역량 모델을 기반으로<br/>
                나의 현재 리더십 수준을 진단하고 성장 방향을 모색해보세요.
              </p>
              <button className="btn btn-primary" onClick={() => setStep('diagnosis')}>
                진단 시작하기
              </button>
            </div>
          )}

          {step === 'diagnosis' && (
            <div className="card fade-in">
              <div className="mb-6">
                <div className="flex justify-between items-center mb-2">
                  <span className="text-sm font-semibold text-gray-500">
                    {currentCategoryIndex + 1} / {diagnosisData.length}
                  </span>
                  <span className="text-sm font-semibold text-blue-600">{Math.round(progress)}%</span>
                </div>
                <div className="w-full bg-gray-200 rounded-full h-2.5">
                  <div className="bg-blue-600 h-2.5 rounded-full progress-bar" style={{width: `${progress}%`}}></div>
                </div>
              </div>

              <div className="text-center mb-6">
                 <i className={`${currentCategory.icon} text-3xl text-blue-500 mb-2`}></i>
                 <h2 className="text-2xl font-bold">{currentCategory.category}</h2>
              </div>
              
              <div className="space-y-6">
                {currentCategory.questions.map((q, qIndex) => (
                  <div key={qIndex} className="p-4 bg-gray-50 rounded-lg border border-gray-200">
                    <p className="font-semibold mb-3 text-gray-800">{qIndex + 1}. {q}</p>
                    <div className="flex justify-around items-center">
                      <span className="text-sm text-gray-500">전혀<br/>아니다</span>
                      {[1, 2, 3, 4, 5].map(score => (
                        <label key={score} className="cursor-pointer">
                          <input
                            type="radio"
                            name={`${currentCategoryIndex}-${qIndex}`}
                            className="peer sr-only"
                            value={score}
                            checked={answers[q] === score}
                            onChange={() => handleAnswer(q, score)}
                          />
                          <div className="w-8 h-8 rounded-full flex items-center justify-center text-gray-500 border-2 border-gray-300 transition peer-checked:bg-blue-500 peer-checked:text-white peer-checked:border-blue-500">
                            {score}
                          </div>
                        </label>
                      ))}
                      <span className="text-sm text-gray-500">매우<br/>그렇다</span>
                    </div>
                  </div>
                ))}
              </div>

              <div className="flex justify-between mt-8">
                <button className="btn bg-gray-200 text-gray-700 hover:bg-gray-300" onClick={handlePrev} disabled={currentCategoryIndex === 0}>
                  이전
                </button>
                {currentCategoryIndex < diagnosisData.length - 1 ? (
                  <button className="btn btn-primary" onClick={handleNext}>
                    다음
                  </button>
                ) : (
                  <button 
                    className="btn btn-primary" 
                    onClick={handleSubmit} 
                    disabled={answeredQuestions < totalQuestions}
                  >
                    결과 보기
                  </button>
                )}
              </div>
            </div>
          )}

          {step === 'result' && (
            <div className="card fade-in">
              <div className="text-center mb-6">
                <h1 className="text-3xl font-bold">리더십 진단 결과</h1>
                <p className="text-gray-600 mt-2">나의 리더십 강점과 개선점을 확인해보세요.</p>
              </div>

              <div className="w-full mx-auto" style={{ height: '450px', maxWidth: '500px' }}>
                <RadarChart scores={scores} />
              </div>

              <div className="mt-8">
                <h3 className="text-xl font-bold mb-4 text-center">역량별 분석 및 제언</h3>
                <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
                  {diagnosisData.map((d, i) => {
                    const score = parseFloat(scores[i]);
                    let advice, bgColor, textColor;
                    if (score >= 4.0) {
                      advice = "매우 우수한 강점 역량입니다. 현재 수준을 유지하며 다른 리더에게 긍정적인 영향을 전파해보세요.";
                      bgColor = "bg-blue-100";
                      textColor = "text-blue-800";
                    } else if (score >= 3.0) {
                      advice = "안정적인 역량입니다. 더욱 강화하기 위한 구체적인 실행 계획을 세워보는 것을 추천합니다.";
                      bgColor = "bg-green-100";
                      textColor = "text-green-800";
                    } else {
                      advice = "성장을 위해 노력이 필요한 영역입니다. 관련 교육이나 실천 가이드를 참고하여 개선해보세요.";
                      bgColor = "bg-yellow-100";
                      textColor = "text-yellow-800";
                    }
                    return (
                      <div key={i} className={`p-4 rounded-lg ${bgColor}`}>
                        <div className="flex items-center justify-between mb-1">
                          <h4 className={`font-bold ${textColor}`}>{d.category}</h4>
                          <span className={`font-extrabold text-lg ${textColor}`}>{score.toFixed(2)}</span>
                        </div>
                        <p className={`text-sm ${textColor}`}>{advice}</p>
                      </div>
                    )
                  })}
                </div>
              </div>

              <div className="text-center mt-8">
                <button className="btn btn-primary" onClick={handleRestart}>
                  다시 진단하기
                </button>
              </div>
            </div>
          )}
        </div>
      );
    }

    ReactDOM.createRoot(document.getElementById("root")).render(<App />);
  </script>
</body>
</html>
# dong
