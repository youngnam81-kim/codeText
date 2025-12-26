// src/components/auth/RegisterModal.jsx
import React, { useState, useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import api from '../../api';
import './modalStyles.css';

function RegisterModal({ isOpen, onClose }) {
    // ⭐⭐ 모든 훅 호출은 여기에! (조건부 렌더링보다 먼저) ⭐⭐
    const { isAuthenticated } = useSelector((state) => state.auth); // 훅1
    const currentLoggedInUserId = useSelector((state) => state.auth.userId);
    const [userId, setUserId] = useState(''); // 모달 내에서 입력받는 userId
    const [userName, setUserName] = useState('');
    const [password, setPassword] = useState('');
    const [email, setEmail] = useState('');

    const [cashPoint, setCashPoint] = useState('');
    const [gradePoint, setGradePoint] = useState('');
    const [agreeAt, setAgreeAt] = useState(false);

    const [phoneNumber, setPhoneNumber] = useState('');
    const [message, setMessage] = useState('');
    const [isLoading, setIsLoading] = useState(false);
    const dispatch = useDispatch(); // 액션을 디스패치할 때 필요 (예: 로그인 후 상태 업데이트)

    // useEffect 훅도 여기에 선언되어야 합니다.
    useEffect(() => {
        // isAuthenticated가 true이고, 모달이 열려있을 때만 getUserInfo를 호출하는 조건은
        // 이펙트 내부에서 제어합니다.

        if (isOpen && isAuthenticated) { // ⭐ isOpen도 이펙트 의존성으로 추가해야 합니다.
            // 만약 `getUserInfo`가 로그인된 사용자의 정보를 가져오는 것이라면,
            // `userId`는 Redux 스토어(currentLoggedInUserId)에서 가져와야 합니다.
            // 지금 코드에서는 모달 내부의 `userId` state를 보내고 있습니다.
            // 의도가 명확하다면 그대로 사용하고, 아니라면 로그인된 userId를 넘겨야 합니다.
            getUserInfo();
        }
        // 모달이 닫힐 때 상태를 초기화하고 싶다면 여기에 클린업 함수를 추가할 수 있습니다.
        return () => {
            setMessage('');
            setIsLoading(false);
            // 필요한 다른 상태 초기화
        };
    }, [isOpen, isAuthenticated, userId]);

    if (!isOpen) {
        if (userId !== '') setUserId('');
        if (userName !== '') setUserName('');
        if (password !== '') setPassword('');
        if (email !== '') setEmail('');
        if (phoneNumber !== '') setPhoneNumber('');
        if (message !== '') setMessage('');
        if (agreeAt !== false) setAgreeAt(false);
        if (isLoading !== false) setIsLoading(false);
        return null;
    }

    const getUserInfo = async (e) => {
        setIsLoading(true);
        try {

            // 로그인된 사용자의 정보를 요청할 때는 Redux에서 가져온 loggedInUserId를 사용
            const response = await api.get('/user/userinfo', {
                params: { userId: currentLoggedInUserId }
            });

            console.log('User Info Response:', response.data);

            // 가져온 정보를 모달 상태에 채우기
            setUserId(response.data.userId || ''); // userId는 read-only로 둘 수도 있습니다.
            setUserName(response.data.userName || '');
            setEmail(response.data.email || '');
            setPhoneNumber(response.data.phoneNumber || '');
            setCashPoint(response.data.cashPoint);
            setGradePoint(response.data.gradePoint);
            setAgreeAt(response.data.agreeAt || false);

        } catch (error) {
            setMessage(error.response?.data?.message || '정보 가져오기 실패');
        } finally {
            setIsLoading(false);
        }
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        setIsLoading(true);
        setMessage('');
        try {
            if (isAuthenticated) {
                handleUpdateSubmit(e);
                return;
            }

            const response = await api.post('/user/register', { userId, userName, password, email, phoneNumber, agreeAt });
            setMessage(response.data.message || '회원가입 성공!');
            alert('회원가입이 완료되었습니다. 로그인해주세요.');
            onClose();
            setUserId('');
            setUserName('');
            setPassword('');
            setEmail('');
            setAgreeAt('');

        } catch (error) {
            setMessage(error.response?.data?.message || '회원가입 실패');
        } finally {
            setIsLoading(false);
        }
    };

    const handleUpdateSubmit = async (e) => {
        e.preventDefault(); // 폼 기본 동작 방지
        setIsLoading(true);
        setMessage('');
        try {
            // 정보 수정 로직 (예시)
            // 로그인된 사용자의 ID를 기반으로 업데이트 (Redux 상태 사용 권장)
            // const response = await api.post('/user/update', { currentLoggedInUserId, userName, password, email, phoneNumber });
            // setMessage(response.data.message || '정보 수정 성공!');
            // alert('정보 수정이 완료되었습니다.');
            onClose();
        } catch (error) {
            setMessage(error.response?.data?.message || '정보 수정 실패');
        } finally {
            setIsLoading(false);
        }
    };

    const formatAgreeAt = (isoString) => {
        if (!isoString) return '';
        try {
            const date = new Date(isoString);
            if (isNaN(date.getTime())) { // 유효하지 않은 날짜인 경우
                return isoString; // 원본 문자열 반환
            }
            // 예시: "2025년 12월 26일" 형식으로 포맷팅
            // 옵션을 조절하여 원하는 포맷을 만들 수 있습니다.
            return date.toLocaleDateString('ko-KR', {
                year: 'numeric',
                month: 'long',
                day: 'numeric'
            });
            // 시간까지 포함하려면:
            // return date.toLocaleString('ko-KR', {
            //     year: 'numeric', month: 'long', day: 'numeric',
            //     hour: '2-digit', minute: '2-digit', second: '2-digit',
            //     hour12: false // 24시간 형식
            // });
        } catch (e) {
            console.error("Failed to format date:", e);
            return isoString; // 에러 발생 시 원본 문자열 반환
        }
    };

    const isAgreeAtValid = (isoString) => {
        if (!isoString) return false;
        try {
            const date = new Date(isoString);
            return !isNaN(date.getTime());
        } catch (e) {
            return false;
        }
    }

    // 렌더링 부분
    return (
        <>
            <div className="modal-overlay">
                <div className="modal-content">
                    <button onClick={onClose} className="modal-close-button">X</button>
                    <h2 style={{ marginBottom: '20px', color: 'black' }}>{isAuthenticated ? '내 정보' : '회원가입'}</h2>
                    <form onSubmit={handleSubmit} style={{ display: 'flex', flexDirection: 'column', gap: '10px' }}>

                        {/* {!isAuthenticated && ( // 회원가입 시에만 userId 입력
                            <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                                <label htmlFor="registerUserId" style={{ minWidth: '80px', textAlign: 'right' }}>아이디:</label>
                                <input
                                    id="registerUserId"
                                    type="text"
                                    value={userId}
                                    onChange={(e) => setUserId(e.target.value)}
                                    className="modal-input"
                                    autoComplete="username"
                                    style={{ flexGrow: 1 }}
                                />
                            </div>
                        )} */}

                        <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                            <label htmlFor="userNameInput" style={{ minWidth: '80px', textAlign: 'right' }}>이름:</label>
                            <input
                                id="userNameInput"
                                type="text"
                                value={userName}
                                onChange={(e) => setUserName(e.target.value)}
                                className="modal-input"
                                autoComplete="name" // "current-username" 보다 "name"이 일반적
                                readOnly={isAuthenticated}
                                style={{ flexGrow: 1 }}
                            />
                        </div>

                        <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                            <label htmlFor="passwordInput" style={{ minWidth: '80px', textAlign: 'right' }}>비밀번호:</label>
                            <input
                                id="passwordInput"
                                type="password"
                                value={password}
                                onChange={(e) => setPassword(e.target.value)}
                                className="modal-input"
                                autoComplete={isAuthenticated ? "current-password" : "new-password"} // 로그인 여부에 따라 변경
                                style={{ flexGrow: 1 }}
                            />
                        </div>

                        <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                            <label htmlFor="emailInput" style={{ minWidth: '80px', textAlign: 'right' }}>이메일:</label>
                            <input
                                id="emailInput"
                                type="email" // type="email"로 변경하여 유효성 검사 및 키보드 최적화
                                value={email}
                                onChange={(e) => setEmail(e.target.value)}
                                className="modal-input"
                                autoComplete="email" // "current-email" 보다 "email"이 일반적
                                style={{ flexGrow: 1 }}
                            />
                        </div>

                        <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                            <label htmlFor="phoneNumberInput" style={{ minWidth: '80px', textAlign: 'right' }}>전화번호:</label>
                            <input
                                id="phoneNumberInput"
                                type="tel" // type="tel"로 변경하여 숫자 키패드 및 유효성 검사 힌트
                                placeholder="01000000000"
                                value={phoneNumber}
                                onChange={(e) => setPhoneNumber(e.target.value)}
                                className="modal-input"
                                autoComplete="tel-national"
                                style={{ flexGrow: 1 }}
                            />
                        </div>


                        {isAuthenticated ? (
                            <>
                                <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                                    <label htmlFor="cashPointInput" style={{ minWidth: '80px', textAlign: 'right' }}>캐시:</label>
                                    <input
                                        id="cashPointInput"
                                        type="text" // 캐시 포인트는 숫자지만 'readOnly'이므로 text 사용
                                        value={cashPoint}
                                        onChange={(e) => setCashPoint(e.target.value)}
                                        className="modal-input"
                                        readOnly={isAuthenticated}
                                        style={{ flexGrow: 1 }}
                                    />
                                </div>
                                <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                                    <label htmlFor="gradePointInput" style={{ minWidth: '80px', textAlign: 'right' }}>등급:</label>
                                    <input
                                        id="gradePointInput"
                                        type="text" // 등급 포인트는 숫자지만 'readOnly'이므로 text 사용
                                        value={gradePoint}
                                        onChange={(e) => setGradePoint(e.target.value)}
                                        className="modal-input"
                                        readOnly={isAuthenticated}
                                        style={{ flexGrow: 1 }}
                                    />
                                </div>
                                <div style={{ display: 'flex', alignItems: 'center', gap: '5px' }}>
                                    <label htmlFor="agreeAtCheckbox" style={{ minWidth: '80px', textAlign: 'right' }}>개인정보 사용 및 수신 동의:</label>
                                    <input
                                        id="agreeAtCheckbox"
                                        type="checkbox"
                                        checked={isAgreeAtValid(agreeAt)} // ✨ agreeAt 데이터가 유효하면 체크됨
                                        disabled // ✨ 체크박스를 사용자가 조작할 수 없도록 비활성화
                                        style={{ width: '20px', height: '20px', margin: '0 5px' }} // 체크박스 크기 조정
                                    />
                                    {/* ✨ 체크박스 옆에 가입일 텍스트 표시 ✨ */}
                                    <span style={{ flexGrow: 1, color: '#333' }}>
                                        {isAgreeAtValid(agreeAt) ? `(동의일: ${formatAgreeAt(agreeAt)})` : '동의하지 않음'}
                                    </span>
                                </div>
                            </>
                        ) : (
                            <>
                                <div style={{ display: 'flex', alignItems: 'center', gap: '5px', margin: '0 auto' }}>
                                    <label htmlFor="agreeAt" style={{ minWidth: '80px', textAlign: 'right' }}>개인정보 사용 및 수신 동의:</label>
                                    <input
                                        id="agreeAt"
                                        type="checkbox"
                                        // checked={isAgreeAtValid(agreeAt)} // ✨ agreeAt 데이터가 유효하면 체크됨
                                        // disabled
                                        checked={agreeAt} // 사용자가 체크할 수 있도록 변경
                                        onChange={(e) => setAgreeAt(e.target.checked)} // 체크 상태 업데이트
                                        style={{ width: '20px', height: '20px', margin: '0 5px' }} // 체크박스 크기 조정
                                    />
                                </div>
                            </>
                        )}

                        {message && <p style={{ color: message.includes('실패') || message.includes('오류') || message.includes('만료') ? 'red' : 'green', fontSize: '14px' }}>{message}</p>}
                        <button type="submit" disabled={isLoading} className="modal-button-register" style={{ margin: '0 auto' }}>
                            {isLoading ? (isAuthenticated ? '수정 중...' : '가입 중...') : (isAuthenticated ? '정보수정' : '회원가입')}
                        </button>
                    </form>
                </div >
            </div>
        </>
    );
}

export default RegisterModal;
