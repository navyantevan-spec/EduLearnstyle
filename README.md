# EduLearnstyle
import React, { useState, useEffect, useCallback, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged, signOut } from 'firebase/auth';
import { getFirestore, doc, setDoc, getDoc, onSnapshot, collection, query, where, updateDoc } from 'firebase/firestore';

// --- Konfigurasi Global Firebase (Disediakan oleh Canvas) ---
const appId = typeof __app_id !== 'undefined' ? __app_id : 'vaksys-default-v2';
const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

// --- Data Kuisioner VAK (20 Pertanyaan, Skala 1-5) ---
const VAK_QUESTIONS = [
  // V - Visual
  { id: 1, text: "Saya lebih suka membaca atau melihat gambar daripada mendengarkan penjelasan.", type: 'V' },
  { id: 2, text: "Saya mengingat informasi terbaik ketika saya melihatnya dalam bentuk diagram atau mind map.", type: 'V' },
  { id: 3, text: "Saya sering mencatat atau membuat daftar untuk mengatur pikiran saya.", type: 'V' },
  { id: 4, text: "Saya mudah terganggu oleh gerakan atau kekacauan di sekitar saya.", type: 'V' },
  { id: 5, text: "Saya sangat memperhatikan warna dan mode pakaian orang lain.", type: 'V' },
  { id: 6, text: "Saya lebih memilih buku bergambar daripada novel tebal.", type: 'V' },
  { id: 7, text: "Saya sering menggunakan bahasa tubuh dan ekspresi wajah saat berbicara.", type: 'V' },
  // A - Auditori
  { id: 8, text: "Saya dapat mengingat detail percakapan dengan mudah.", type: 'A' },
  { id: 9, text: "Saya belajar paling baik melalui diskusi, ceramah, atau mendengarkan rekaman.", type: 'A' },
  { id: 10, text: "Saya sering berbicara sendiri (internal) atau menggerakkan bibir saat membaca.", type: 'A' },
  { id: 11, text: "Saya mudah mengingat nama, tetapi sering lupa wajah.", type: 'A' },
  { id: 12, text: "Saya suka mendengarkan musik saat belajar atau bekerja.", type: 'A' },
  { id: 13, text: "Saya pandai menjelaskan ide secara lisan.", type: 'A' },
  // K - Kinestetik
  { id: 14, text: "Saya perlu bergerak atau berjalan-jalan saat memecahkan masalah.", type: 'K' },
  { id: 15, text: "Saya belajar terbaik dengan melakukan, mencoba, atau mempraktekkan langsung.", type: 'K' },
  { id: 16, text: "Saya menggunakan isyarat tubuh (gestur) saat saya berbicara.", type: 'K' },
  { id: 17, text: "Saya suka menyentuh objek di sekitar saya saat berinteraksi.", type: 'K' },
  { id: 18, text: "Saya memiliki koordinasi mata-tangan yang baik dan suka kegiatan fisik.", type: 'K' },
  { id: 19, text: "Saya merasa sulit untuk duduk diam dalam waktu lama.", type: 'K' },
  { id: 20, text: "Saya mengingat apa yang dilakukan, bukan apa yang dilihat atau didengar.", type: 'K' },
];

/**
 * Menghitung skor VAK dan menentukan gaya belajar dominan.
 */
const analyzeVAK = (answers) => {
  let scores = { V: 0, A: 0, K: 0 };

  VAK_QUESTIONS.forEach(q => {
    const score = answers[q.id] || 0;
    scores[q.type] += score;
  });

  const totalScore = scores.V + scores.A + scores.K;
  const percentages = {
    V: totalScore > 0 ? Math.round((scores.V / totalScore) * 100) : 0,
    A: totalScore > 0 ? Math.round((scores.A / totalScore) * 100) : 0,
    K: totalScore > 0 ? Math.round((scores.K / totalScore) * 100) : 0,
  };

  const maxScore = Math.max(scores.V, scores.A, scores.K);
  const dominantTypes = Object.keys(scores).filter(type => scores[type] === maxScore && maxScore > 0);

  let mainStyle;
  if (dominantTypes.length === 3) {
    mainStyle = 'Campuran (VAK Seimbang)';
  } else if (dominantTypes.length === 2) {
    mainStyle = dominantTypes.join('/') + ' (Kombinasi Dominan)';
  } else if (dominantTypes.length === 1) {
    const styleMap = { V: 'Visual', A: 'Auditori', K: 'Kinestetik' };
    mainStyle = styleMap[dominantTypes[0]];
  } else {
    mainStyle = 'Belum Ada Dominasi Jelas';
  }

  return { scores, percentages, mainStyle };
};

// --- Konten Penjelasan dan Rekomendasi ---
const VAK_CONTENT = {
  V: {
    title: 'Visual',
    icon: '👀',
    desc: 'Kamu paling cepat menangkap info kalau melihatnya. Warna-warni, diagram, dan video adalah sahabat terbaikmu.',
    pros: 'Terorganisir, pembaca cepat, dan jago mengingat detail visual.',
    cons: 'Gampang terdistraksi gerakan di sekitar, butuh lingkungan belajar yang rapi.',
    recs: 'Pakai *flashcard*, bikin *mind map* dengan banyak warna, tonton tutorial, dan catat pelajaran dengan sketsa.',
    color: 'bg-indigo-500',
    hover: 'hover:bg-indigo-600',
  },
  A: {
    title: 'Auditori',
    icon: '👂',
    desc: 'Otakmu paling nyantol sama suara. Dengar ceramah, diskusi, dan musik bisa bikin kamu makin fokus.',
    pros: 'Pandai berkomunikasi lisan, jago mengingat nama dan instruksi lisan, suka mendengarkan.',
    cons: 'Sensitif terhadap kebisingan, sulit konsentrasi di tempat ramai, dan mungkin lambat dalam menulis.',
    recs: 'Diskusi intensif, rekam materi pelajaran, dengerin *podcast* pendidikan, dan coba ulangi materi dengan suara keras.',
    color: 'bg-emerald-500',
    hover: 'hover:bg-emerald-600',
  },
  K: {
    title: 'Kinestetik',
    icon: '🤸',
    desc: 'Belajar sambil gerak dan mencoba langsung! Kamu butuh praktik, eksperimen, dan kegiatan fisik buat nempel di ingatan.',
    pros: 'Cekatan, punya koordinasi yang baik, dan unggul dalam eksperimen atau proyek nyata.',
    cons: 'Sulit duduk diam, butuh istirahat sering, dan gampang bosan dengan metode yang pasif.',
    recs: 'Eksperimen di lab, main peran (roleplay), belajar sambil jalan kaki, atau gunakan model 3D dan alat peraga interaktif.',
    color: 'bg-rose-500',
    hover: 'hover:bg-rose-600',
  },
};

// --- Komponen Visualisasi Grafik Batang Youthful ---
const VAKBarChart = ({ data }) => {
  const chartData = [
    { type: 'V', value: data.V, label: 'Visual', color: VAK_CONTENT.V.color },
    { type: 'A', value: data.A, label: 'Auditori', color: VAK_CONTENT.A.color },
    { type: 'K', value: data.K, label: 'Kinestetik', color: VAK_CONTENT.K.color },
  ];

  return (
    <div className="space-y-6">
      {chartData.map((item) => (
        <div key={item.type} className="flex flex-col">
          <div className="flex justify-between mb-1 font-semibold text-gray-700 dark:text-gray-200">
            <span>{item.label} ({item.type})</span>
            <span>{item.value}%</span>
          </div>
          <div className="h-4 bg-gray-200 dark:bg-gray-700 rounded-full overflow-hidden">
            <div
              className={`h-full rounded-full transition-all duration-1000 ease-out ${item.color}`}
              style={{ width: `${item.value}%`, boxShadow: '0 0 10px rgba(0,0,0,0.1)' }}
            ></div>
          </div>
        </div>
      ))}
    </div>
  );
};

// --- Global Notification Component (Toast) ---
const Toast = ({ message, type, onClose }) => {
    const colorMap = {
        success: 'bg-green-500',
        error: 'bg-red-500',
        info: 'bg-blue-500',
    };

    useEffect(() => {
        const timer = setTimeout(() => {
            onClose();
        }, 4000);
        return () => clearTimeout(timer);
    }, [onClose]);

    return (
        <div className={`fixed bottom-5 right-5 p-4 rounded-xl text-white shadow-2xl z-50 transition-transform duration-500 transform ${colorMap[type] || 'bg-gray-800'}`}>
            <div className="flex items-center">
                <span className="mr-3 text-xl">{type === 'success' ? '🎉' : type === 'error' ? '❌' : 'ℹ️'}</span>
                <p className="font-medium">{message}</p>
                <button onClick={onClose} className="ml-4 opacity-75 hover:opacity-100">&times;</button>
            </div>
        </div>
    );
};


// --- Layout Utama ---
const App = () => {
  // State Firebase & Auth
  const [db, setDb] = useState(null);
  const [auth, setAuth] = useState(null);
  const [userId, setUserId] = useState(null);
  const [userRole, setUserRole] = useState(null); // 'siswa', 'guru', 'admin', atau null

  // State Aplikasi
  const [currentPage, setCurrentPage] = useState('login');
  const [loading, setLoading] = useState(true);
  const [isAuthenticated, setIsAuthenticated] = useState(false);
  const [toast, setToast] = useState(null); // { message, type }

  // State Khusus Siswa
  const [answers, setAnswers] = useState({});
  const [analysisResult, setAnalysisResult] = useState(null);

  // State Khusus Guru/Admin (Data Global)
  const [studentData, setStudentData] = useState([]);

  // Fungsi untuk menampilkan Toast
  const showToast = useCallback((message, type = 'info') => {
    setToast({ message, type });
  }, []);

  // Inisialisasi Firebase dan Auth
  useEffect(() => {
    if (firebaseConfig) {
      const app = initializeApp(firebaseConfig);
      const firestore = getFirestore(app);
      const authentication = getAuth(app);
      setDb(firestore);
      setAuth(authentication);

      const unsubscribe = onAuthStateChanged(authentication, (user) => {
        if (user) {
          setUserId(user.uid);
          setIsAuthenticated(true);
          fetchUserRole(firestore, user.uid);
        } else {
          setUserId(null);
          setUserRole(null);
          setIsAuthenticated(false);
          setLoading(false);
        }
      });

      const authenticate = async () => {
        try {
          if (initialAuthToken) {
            await signInWithCustomToken(authentication, initialAuthToken);
          } else {
            await signInAnonymously(authentication);
          }
        } catch (error) {
          console.error("Firebase Auth Error:", error);
          showToast("Gagal Otentikasi. Cek koneksi Anda.", "error");
          setLoading(false);
        }
      };

      authenticate();
      return () => unsubscribe();
    } else {
      console.warn("Firebase config not found. Running in simulation mode.");
      setTimeout(() => setLoading(false), 1000);
    }
  }, [showToast]);

  // Ambil peran pengguna dari Firestore
  const fetchUserRole = useCallback(async (firestore, uid) => {
    try {
      const userRef = doc(firestore, 'artifacts', appId, 'public', 'data', 'users', uid);
      const userSnap = await getDoc(userRef);
      if (userSnap.exists()) {
        const userData = userSnap.data();
        setUserRole(userData.role);
        setCurrentPage('dashboard');
        showToast(`Selamat datang kembali, ${userData.role.toUpperCase()}!`, "success");
      } else {
        // Asumsi user baru adalah 'siswa'
        const newUser = { userId: uid, name: `Siswa-${uid.substring(0, 4)}`, role: 'siswa', created: new Date() };
        await setDoc(userRef, newUser);
        setUserRole('siswa');
        setCurrentPage('dashboard');
        showToast("Akun Siswa Baru dibuat. Selamat datang!", "success");
      }
    } catch (error) {
      console.error("Error fetching user role:", error);
      showToast("Gagal memuat profil pengguna.", "error");
    } finally {
      setLoading(false);
    }
  }, [showToast]);
  
  // --- Fungsi Akses Data Siswa (Guru/Admin Dashboard) ---
  useEffect(() => {
    if (db && userId && (userRole === 'guru' || userRole === 'admin')) {
      const usersRef = collection(db, 'artifacts', appId, 'public', 'data', 'users');
      // Mengambil semua user, dan hanya yang memiliki mainStyle dianggap 'siswa' yang sudah tes
      const q = query(usersRef, where('role', '==', 'siswa'));

      const unsubscribe = onSnapshot(q, async (snapshot) => {
        const studentDocs = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
        
        // Ambil hasil VAK dari koleksi terpisah
        const resultsRef = collection(db, 'artifacts', appId, 'public', 'data', 'vak_results');
        const resultsSnap = await getDocs(resultsRef);
        const resultsMap = resultsSnap.docs.reduce((acc, doc) => {
            acc[doc.id] = doc.data().analysis;
            return acc;
        }, {});

        const combinedData = studentDocs.map(student => ({
            ...student,
            analysis: resultsMap[student.id] || null
        }));
        
        setStudentData(combinedData);
      }, (error) => {
        console.error("Error fetching student data:", error);
        showToast("Gagal memuat data siswa.", "error");
      });

      return () => unsubscribe();
    }
  }, [db, userId, userRole, showToast]);

  // --- Fungsi Khusus Siswa: Ambil Hasil VAK Siswa Sendiri ---
  useEffect(() => {
    if (db && userId && userRole === 'siswa') {
        const studentRef = doc(db, 'artifacts', appId, 'public', 'data', 'vak_results', userId);
        const unsubscribe = onSnapshot(studentRef, (docSnap) => {
            if (docSnap.exists()) {
                const result = docSnap.data();
                setAnalysisResult(result.analysis);
                setCurrentPage('hasil');
            } else {
                // Jika belum ada hasil, arahkan ke kuisioner
                setCurrentPage('kuisioner');
            }
        }, (error) => {
            console.error("Error fetching student result:", error);
        });

        return () => unsubscribe();
    }
  }, [db, userId, userRole]);

  // --- Aksi Pindah Halaman ---
  const navigate = (page) => {
    setCurrentPage(page);
  };

  // --- Halaman Login (Tampilan Kekinian) ---
  const LoginPage = () => {
    const handleLogin = (role) => {
      // Simulasi set role untuk demo, karena auth di Canvas otomatis
      if (!auth) {
        setUserRole(role);
        setCurrentPage('dashboard');
        showToast(`Masuk sebagai ${role.toUpperCase()} (Simulasi)`, "info");
      } else {
         showToast("Otentikasi telah dilakukan otomatis. Silakan refresh jika perlu otentikasi ulang.", "info");
      }
    };

    return (
      <div className="flex flex-col items-center justify-center min-h-screen bg-gray-50 dark:bg-gray-900 p-4">
        <div className="bg-white dark:bg-gray-800 p-8 rounded-3xl shadow-2xl w-full max-w-md border-t-8 border-indigo-500 transform hover:shadow-indigo-500/50 transition duration-300">
          <h2 className="text-4xl font-black text-gray-900 dark:text-white mb-2 text-center">VAK<span className="text-indigo-500">.ID</span></h2>
          <p className="text-center text-gray-500 dark:text-gray-400 mb-8 font-medium">Temukan Gaya Belajarmu Sekarang</p>
          <div className="space-y-4">
            <RoleButton role="Siswa" icon="🧑‍🎓" color="bg-indigo-600" onClick={() => handleLogin('siswa')} />
            <RoleButton role="Guru" icon="👨‍🏫" color="bg-emerald-600" onClick={() => handleLogin('guru')} />
            <RoleButton role="Admin" icon="👑" color="bg-rose-600" onClick={() => handleLogin('admin')} />
          </div>
        </div>
      </div>
    );
  };
  
  // Komponen Tombol Peran
  const RoleButton = ({ role, icon, color, onClick }) => (
    <button
      onClick={onClick}
      className={`w-full py-4 px-4 ${color} hover:opacity-90 text-white font-bold text-lg rounded-xl shadow-lg transition duration-300 transform hover:scale-[1.03] flex items-center justify-center space-x-3`}
    >
      <span className="text-2xl">{icon}</span>
      <span>Masuk Sebagai {role}</span>
    </button>
  );

  // --- Halaman Kuisioner Gaya Belajar (Interaktif) ---
  const KuisionerPage = () => {
    const [currentAnswers, setCurrentAnswers] = useState(answers);
    const [currentStep, setCurrentStep] = useState(0); // 0 sampai VAK_QUESTIONS.length - 1

    const handleAnswerChange = (questionId, score) => {
      setCurrentAnswers(prev => ({
        ...prev,
        [questionId]: score
      }));
      // Auto-next question on selection
      if (currentStep < VAK_QUESTIONS.length - 1) {
          setTimeout(() => setCurrentStep(prev => prev + 1), 200);
      }
    };

    const handleSubmit = async () => {
      const totalQuestions = VAK_QUESTIONS.length;
      const answeredQuestions = Object.keys(currentAnswers).length;

      if (answeredQuestions < totalQuestions) {
        showToast(`Lengkapi dulu ${totalQuestions - answeredQuestions} pertanyaan sisanya ya!`, "error");
        return;
      }

      setAnswers(currentAnswers);
      const result = analyzeVAK(currentAnswers);
      setAnalysisResult(result);
      
      if (db && userId) {
          try {
              const resultRef = doc(db, 'artifacts', appId, 'public', 'data', 'vak_results', userId);
              await setDoc(resultRef, { 
                  userId,
                  answers: currentAnswers,
                  analysis: result,
                  timestamp: new Date(),
                  mainStyle: result.mainStyle,
              });
              
              const userRef = doc(db, 'artifacts', appId, 'public', 'data', 'users', userId);
              await updateDoc(userRef, { mainStyle: result.mainStyle });

              showToast("Hasil tes Anda berhasil disimpan!", "success");
              setCurrentPage('hasil');
          } catch (error) {
              console.error("Error saving VAK results:", error);
              showToast("Gagal menyimpan hasil, tapi hasilnya sudah dihitung!", "error");
              setCurrentPage('hasil');
          }
      } else {
        setCurrentPage('hasil');
      }
    };
    
    const question = VAK_QUESTIONS[currentStep];
    const progress = Math.round(((currentStep + 1) / VAK_QUESTIONS.length) * 100);

    return (
      <div className="p-4 sm:p-8 max-w-xl mx-auto">
        <h2 className="text-3xl font-bold text-gray-900 dark:text-white mb-6 text-center">Quiz VAK (Visual, Auditori, Kinestetik)</h2>
        
        {/* Progress Bar */}
        <div className="mb-8">
            <div className="h-2 bg-gray-200 rounded-full overflow-hidden mb-1">
                <div className="h-full bg-indigo-500 transition-all duration-500" style={{ width: `${progress}%` }}></div>
            </div>
            <p className="text-sm text-gray-600 dark:text-gray-400 text-center font-medium">{currentStep + 1} dari {VAK_QUESTIONS.length} Pertanyaan ({progress}%)</p>
        </div>
        
        <div className="bg-white dark:bg-gray-800 p-6 sm:p-8 rounded-3xl shadow-xl border-t-4 border-indigo-500 min-h-[300px] flex flex-col justify-between">
            {question && (
                <div>
                    <p className="text-xl font-semibold text-gray-900 dark:text-white mb-6 text-center transition-opacity duration-300">
                      <span className="text-indigo-500 mr-2">{question.type} -</span> {question.text}
                    </p>
                    
                    <div className="flex justify-between items-center text-xs text-gray-500 dark:text-gray-400 mb-4">
                        <span className="font-bold">1 (Sangat Tidak Setuju)</span>
                        <span className="font-bold">5 (Sangat Setuju)</span>
                    </div>

                    <div className="flex justify-between space-x-2">
                      {[1, 2, 3, 4, 5].map(score => (
                        <button
                          key={score}
                          onClick={() => handleAnswerChange(question.id, score)}
                          className={`w-12 h-12 flex items-center justify-center rounded-full text-lg font-bold transition duration-200 transform hover:scale-110 
                            ${currentAnswers[question.id] === score 
                                ? 'bg-indigo-500 text-white shadow-md shadow-indigo-500/50' 
                                : 'bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300 hover:bg-indigo-100 dark:hover:bg-indigo-900'}`
                          }
                        >
                          {score}
                        </button>
                      ))}
                    </div>
                </div>
            )}
            
            <div className="flex justify-between mt-8">
                <button
                    onClick={() => setCurrentStep(prev => Math.max(0, prev - 1))}
                    disable
