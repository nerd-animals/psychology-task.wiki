# component

## button

import React from 'react';

export default function button({
  label,
  onClick,
}: {
  label: string;
  onClick: () => void;
}) {
  return (
    <button className="border p-1" type="button" onClick={onClick}>
      {label}
    </button>
  );
}

## container

import React from 'react';

export default function container({ children }: { children: React.ReactNode }) {
  return <div className="">{children}</div>;
}

## initialization

export default function initialization() {
  return <div>Initialzing...</div>;
}

## interlude

export default function interlude() {
  return <div>session changing...</div>;
}

## taskBox

import { useEffect, useRef, useState } from 'react';
import { DIFF_FLAG, NONE_FLAG, SAME_FLAG, Session } from '../lib/type';

const SAME_FLAG_CODE = 'ControlRight';
const DIFF_FLAG_CODE = 'ControlLeft';

export default function taskBox({
  taskList,
  waitTime,
  visibleTime,
  setIsFinished,
  save,
}: {
  taskList: number[];
  waitTime: number;
  visibleTime: number;
  setIsFinished: (isFinished: boolean) => void;
  save: (taskIndex: number, submittedAnswer: string, duration: number) => void;
}) {
  const [index, setIndex] = useState<number>(0);
  const [isVisible, setIsVisible] = useState<boolean>(true);
  const submittedAnswerRef = useRef<string>(NONE_FLAG);
  const initialTimeRef = useRef<number>(window.performance.now());
  const durationRef = useRef<number>(-1);
  const visibleTimer = useRef<number>();

  useEffect(() => {
    if (index >= taskList.length) {
      setIsFinished(true);
      return undefined;
    }

    visibleTimer.current = window.setTimeout(() => {
      setIsVisible(false);

      visibleTimer.current = window.setTimeout(() => {
        save(index, submittedAnswerRef.current, durationRef.current);
        setIsVisible(true);
        setIndex((prev) => prev + 1);
        initialTimeRef.current = window.performance.now();
        submittedAnswerRef.current = NONE_FLAG;
        durationRef.current = -1;
      }, waitTime);
    }, visibleTime);

    return () => window.clearTimeout(visibleTimer.current);
  }, [index]);

  // key event
  useEffect(() => {
    const onKeydown = (e: KeyboardEvent) => {
      e.preventDefault();
      if (submittedAnswerRef.current) return; //

      if (e.code === DIFF_FLAG_CODE) {
        submittedAnswerRef.current = DIFF_FLAG;
        durationRef.current = window.performance.now() - initialTimeRef.current;
      } else if (e.code === SAME_FLAG_CODE) {
        submittedAnswerRef.current = SAME_FLAG;
        durationRef.current = window.performance.now() - initialTimeRef.current;
      }
    };
    window.addEventListener('keydown', onKeydown);

    return () => window.removeEventListener('keydown', onKeydown);
  }, []);

  return <div>{isVisible ? taskList.at(index) : '+'}</div>;
}

# lib/type

export const DIFF_FLAG = 'diff';
export const SAME_FLAG = 'same';
export const NONE_FLAG = '-';

export type AppStep =
  | 'home'
  | 'setting'
  | 'setup'
  | 'stand-by'
  | 'explain'
  | 'trial'
  | 'pre-task'
  | 'task'
  | 'post-task';

export interface Session {
  id: string;
  taskList: number[];
  solutionList: string[];
}

export interface AppSetting {
  backCount: number;
  initializeTime: number; // ms
  visibleTime: number; // ms
  waitTime: number; // ms
  sessionChangeTime: number; // ms
  trialSession: Session;
  sessionList: Session[];
}

export interface Result {
  sessionIndex: number;
  taskIndex: number;
  value: number;
  solution: string;
  submittedAnswer: string;
  duration: number;
}

export interface Subject {
  subjectId: string; // uuid
  subjectLabel: string; // anything
  date: Date;
}

# step

## explain

import React from 'react';
import { AppSetting, AppStep } from '../lib/type';
import Button from '../component/button';

export default function explain({
  appSetting,
  setAppStep,
}: {
  appSetting: AppSetting;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return (
    <>
      <div>과제 설명</div>
      {appSetting.trialSession.taskList.length ? (
        <Button label="연습 문제" onClick={() => setAppStep('trial')} />
      ) : (
        <Button label="과제 시작" onClick={() => setAppStep('task')} />
      )}
    </>
  );
}

## home

import React from 'react';
import { AppStep, AppSetting } from '../lib/type';
import Button from '../component/button';

export default function home({
  appSetting,
  setAppStep,
}: {
  appSetting: AppSetting;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  const isReady = () => {
    if (appSetting.sessionList.length === 0) return false;
    if (appSetting.sessionList.some((session) => session.taskList.length === 0))
      return false;
    return true;
  };

  return (
    <>
      <div>N-back Task</div>
      <Button
        label="Start"
        onClick={() => {
          if (isReady()) {
            setAppStep('setup');
          } else {
            window.alert('설정을 완료해주세요.');
          }
        }}
      />
      <Button label="Setting" onClick={() => setAppStep('setting')} />
    </>
  );
}

## postTask

import React, { useEffect, useState } from 'react';
import { CSVDownload, CSVLink } from 'react-csv';
import { AppStep, Subject, Result } from '../lib/type';
import Button from '../component/button';

export default function postTask({
  subject,
  resultList,
  clearResultList,
  setAppStep,
}: {
  subject: Subject;
  resultList: Result[];
  clearResultList: () => void;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  const [isFinished, setIsFinished] = useState<boolean>(false);

  useEffect(() => {
    // 로딩 및 종료 화면 필요
    clearResultList();
  }, []);

  return (
    <>
      <div>Thank you</div>
      <CSVDownload
        data={resultList}
        target="_blank"
        filename={`${subject.subjectLabel}-${subject.date.toDateString()}`}
      />
      <Button label="메인으로 돌아가기" onClick={() => setAppStep('home')} />
    </>
  );
}

## preTask

import React from 'react';
import { AppStep } from '../lib/type';
import Button from '../component/button';

export default function preTask({
  setAppStep,
}: {
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return <Button label="본 과제 시작하기" onClick={() => setAppStep('task')} />;
}


## setting

import React, { ChangeEvent, useEffect, useState } from 'react';
import { v4 as uuid } from 'uuid';
import {
  AppSetting,
  AppStep,
  Session,
  DIFF_FLAG,
  SAME_FLAG,
  NONE_FLAG,
} from '../lib/type';
import Button from '../component/button';

const VALID_BACK_COUNT = [2, 3, 4];

export default function setting({
  appSetting,
  setAppSetting,
  setAppStep,
}: {
  appSetting: AppSetting;
  setAppSetting: (s: AppSetting) => void;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  const [newAppSetting, setNewAppSetting] = useState<AppSetting>({
    ...appSetting,
  });

  const solveSession = (session: Session) => {
    const { backCount } = newAppSetting;

    const solutionList = session.taskList.map((value, index) => {
      if (index < backCount) {
        return NONE_FLAG;
      }
      const nBackValue = session.taskList.at(index - backCount);

      if (value === nBackValue) {
        return SAME_FLAG;
      }
      return DIFF_FLAG;
    });

    const solvedSession = { ...session, solutionList: [...solutionList] };
    return solvedSession;
  };

  return (
    <>
      <div>
        <Button
          label="add Session"
          onClick={() =>
            setNewAppSetting({
              ...newAppSetting,
              sessionList: [
                ...newAppSetting.sessionList,
                { id: uuid(), taskList: [], solutionList: [] },
              ],
            })
          }
        />
        <Button
          label="remove Last Session"
          onClick={() => {
            setNewAppSetting({
              ...newAppSetting,
              sessionList: [
                ...newAppSetting.sessionList.slice(
                  0,
                  newAppSetting.sessionList.length - 1
                ),
              ],
            });
          }}
        />
      </div>
      <div>
        <input
          type="number"
          value={newAppSetting.backCount}
          onChange={(e: ChangeEvent<HTMLInputElement>) => {
            const value = e.target.valueAsNumber || 0;
            if (VALID_BACK_COUNT.includes(value)) {
              setNewAppSetting({ ...newAppSetting, backCount: value });
            } else {
              // alert
            }
          }}
        />
        <input
          type="number"
          placeholder="initializeTime(ms)"
          value={newAppSetting.initializeTime}
          onChange={(e: ChangeEvent<HTMLInputElement>) => {
            const value = e.target.valueAsNumber || 0;
            setNewAppSetting({ ...newAppSetting, initializeTime: value });
          }}
        />
        <input
          type="number"
          placeholder="sessionChangeTime(ms)"
          value={newAppSetting.sessionChangeTime}
          onChange={(e: ChangeEvent<HTMLInputElement>) => {
            const value = e.target.valueAsNumber || 0;
            setNewAppSetting({ ...newAppSetting, sessionChangeTime: value });
          }}
        />
        <input
          type="number"
          placeholder="visibleTime(ms)"
          value={newAppSetting.visibleTime}
          onChange={(e: ChangeEvent<HTMLInputElement>) => {
            const value = e.target.valueAsNumber || 0;
            setNewAppSetting({ ...newAppSetting, visibleTime: value });
          }}
        />
        <input
          type="number"
          placeholder="waitTime(ms)"
          value={newAppSetting.waitTime}
          onChange={(e: ChangeEvent<HTMLInputElement>) => {
            const value = e.target.valueAsNumber || 0;
            setNewAppSetting({ ...newAppSetting, waitTime: value });
          }}
        />
        <input
          type="string"
          placeholder="trial"
          defaultValue={newAppSetting.trialSession.taskList.join(',')}
          onChange={(e: ChangeEvent<HTMLInputElement>) => {
            const valueList = e.target.value
              .split(',')
              .filter((x) => x.trim() !== '' && !Number.isNaN(Number(x)));
            setNewAppSetting({
              ...newAppSetting,
              trialSession: {
                ...newAppSetting.trialSession,
                taskList: [...valueList.map((x) => parseInt(x, 10))],
              },
            });
          }}
        />
        {newAppSetting.sessionList.map((session: Session, index) => (
          <input
            key={session.id}
            type="string"
            placeholder={`${index}-main task`}
            defaultValue={session.taskList.join(',')}
            onChange={(e: ChangeEvent<HTMLInputElement>) => {
              const valueList = e.target.value
                .split(',')
                .filter((x) => x.trim() !== '' && !Number.isNaN(Number(x)));

              const originSession: Session = newAppSetting.sessionList[index];
              const newSession: Session = {
                ...originSession,
                taskList: valueList.map((value) => parseInt(value, 10)),
              };

              const newSessionList: Session[] = [
                ...newAppSetting.sessionList.slice(0, index),
                { ...newSession },
                ...newAppSetting.sessionList.slice(index + 1),
              ];

              setNewAppSetting({
                ...newAppSetting,
                sessionList: newSessionList,
              });
            }}
          />
        ))}
      </div>
      <Button label="home" onClick={() => setAppStep('home')} />
      <Button
        label="save"
        onClick={() => {
          const solvedTrialSession = solveSession(newAppSetting.trialSession);
          const solvedSessionList = newAppSetting.sessionList.map((session) =>
            solveSession(session)
          );

          setAppSetting({
            ...newAppSetting,
            trialSession: { ...solvedTrialSession },
            sessionList: [...solvedSessionList],
          });
        }}
      />
    </>
  );
}

## setup

import React, { ChangeEvent, useEffect, useRef } from 'react';
import { v4 as uuid } from 'uuid';
import { AppStep, Subject } from '../lib/type';
import Button from '../component/button';

export default function setup({
  setSubject,
  setAppStep,
}: {
  setSubject: (subject: Subject) => void;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  const inputRef = useRef<string>('');

  const initializeSubject = () => {
    // todo: inputRef가 비어있을 때, toast ui로 경고 띄우기

    setSubject({
      subjectId: uuid(),
      subjectLabel: inputRef.current,
      date: new Date(),
    });
  };

  return (
    <>
      <div>피실험자의 이름 또는 ID를 입력해주세요.</div>
      <div>
        <input
          className="m-1"
          type="text"
          placeholder="Enter Subject Name"
          onChange={(e: ChangeEvent<HTMLInputElement>) => {
            inputRef.current = e.target.value;
          }}
        />
      </div>
      <Button
        label="설정 완료"
        onClick={() => {
          initializeSubject();
          setAppStep('stand-by');
        }}
      />
    </>
  );
}

## standBy

import React from 'react';
import { AppStep, Subject } from '../lib/type';
import Button from '../component/button';

export default function standBy({
  subject,
  setAppStep,
}: {
  subject: Subject;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  return (
    <>
      <div>
        <div>Subject Name: {subject.subjectLabel}</div>
        <Button label="이름 재설정" onClick={() => setAppStep('setup')} />
      </div>

      <Button label="과제 시작" onClick={() => setAppStep('explain')} />
    </>
  );
}

## task

import React, { forwardRef, useEffect, useRef, useState } from 'react';
import { Result, AppSetting, AppStep, Subject } from '../lib/type';
import TaskBox from '../component/taskBox';
import Initialization from '../component/initialization';
import Interlude from '../component/interlude';

export default function task({
  appSetting,
  addResult,
  setAppStep,
}: {
  appSetting: AppSetting;
  addResult: (result: Result) => void;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  const {
    sessionList,
    initializeTime,
    waitTime,
    visibleTime,
    sessionChangeTime,
  } = appSetting;
  const [isInitailized, setIsInitailized] = useState<boolean>(false);
  const [isFinished, setIsFinished] = useState<boolean>(false);
  const [sessionIndex, setSessionIndex] = useState<number>(0);
  const initialTimer = useRef<number>();
  const sessionTimer = useRef<number>();
  const currentSession = sessionList[sessionIndex];

  const save = (
    taskIndex: number,
    submittedAnswer: string,
    duration: number
  ) => {
    const value = currentSession.taskList[taskIndex];
    const solution = currentSession.solutionList[taskIndex];
    const result: Result = {
      sessionIndex,
      taskIndex,
      value,
      solution,
      submittedAnswer,
      duration,
    };
    addResult(result);
  };

  // initialize
  useEffect(() => {
    initialTimer.current = window.setTimeout(
      () => setIsInitailized(true),
      initializeTime
    );

    return () => window.clearTimeout(initialTimer.current);
  }, []);

  // change session
  useEffect(() => {
    if (isFinished === false) return undefined;

    if (sessionIndex < sessionList.length - 1) {
      sessionTimer.current = window.setTimeout(() => {
        setSessionIndex((prev) => prev + 1);
        setIsFinished(false);
      }, sessionChangeTime);
    } else {
      setAppStep('post-task');
    }

    return () => window.clearTimeout(sessionTimer.current);
  }, [isFinished]);

  return (
    <>
      {isInitailized === false && <Initialization />}
      {isInitailized && isFinished && <Interlude />}
      {isInitailized && isFinished === false && (
        <TaskBox
          taskList={currentSession.taskList}
          waitTime={waitTime}
          visibleTime={visibleTime}
          setIsFinished={setIsFinished}
          save={save}
        />
      )}
    </>
  );
}

## trial

import React, { useState, useEffect, useRef } from 'react';
import TaskBox from '../component/taskBox';
import { AppSetting, AppStep, Subject } from '../lib/type';
import Initialization from '../component/initialization';

export default function trial({
  appSetting,
  setAppStep,
}: {
  appSetting: AppSetting;
  setAppStep: React.Dispatch<React.SetStateAction<AppStep>>;
}) {
  const { trialSession, initializeTime, waitTime, visibleTime } = appSetting;
  const [isFinished, setIsFinished] = useState<boolean>(false);
  const [isInitailized, setIsInitailized] = useState<boolean>(false);
  const initialTimer = useRef<number>();

  // initialize
  useEffect(() => {
    if (trialSession.taskList.length === 0) {
      setAppStep('pre-task');
    }

    initialTimer.current = window.setTimeout(
      () => setIsInitailized(true),
      initializeTime
    );

    return () => window.clearTimeout(initialTimer.current);
  }, []);

  useEffect(() => {
    if (isFinished) {
      setAppStep('pre-task');
    }
  }, [isFinished]);

  return (
    <>
      {isInitailized === false && <Initialization />}
      {isInitailized && (
        <TaskBox
          taskList={trialSession.taskList}
          waitTime={waitTime}
          visibleTime={visibleTime}
          setIsFinished={setIsFinished}
          save={(
            taskIndex: number,
            submittedAnswer: string,
            duration: number
          ) => {}}
        />
      )}
    </>
  );
}

# app

import { useState, useRef, useEffect } from 'react';
import Home from './step/home';
import Setup from './step/setup';
import StandBy from './step/standBy';
import Explain from './step/explain';
import Trial from './step/trial';
import PreTask from './step/preTask';
import Task from './step/task';
import PostTask from './step/postTask';
import Setting from './step/setting';
import Container from './component/container';
import { AppSetting, AppStep, Subject, Result } from './lib/type';

const INITIAL_APP_SETTING: AppSetting = {
  backCount: 2,
  initializeTime: 3000,
  visibleTime: 300,
  waitTime: 1000,
  sessionChangeTime: 3000,
  trialSession: { id: 'trial', taskList: [], solutionList: [] },
  sessionList: [],
};

const INITIAL_SUBJECT: Subject = {
  subjectId: '',
  subjectLabel: '',
  date: new Date(),
};

function App() {
  const [appStep, setAppStep] = useState<AppStep>('home');
  const subjectRef = useRef<Subject>(INITIAL_SUBJECT);
  const appSettingRef = useRef<AppSetting>(INITIAL_APP_SETTING);
  const resultRef = useRef<Result[]>([]);

  return (
    <main>
      <Container>
        {appStep === 'home' && (
          <Home appSetting={appSettingRef.current} setAppStep={setAppStep} />
        )}
        {appStep === 'setup' && (
          <Setup
            setSubject={(subject: Subject) => {
              subjectRef.current = subject;
            }}
            setAppStep={setAppStep}
          />
        )}
        {appStep === 'stand-by' && (
          <StandBy subject={subjectRef.current} setAppStep={setAppStep} />
        )}
        {appStep === 'explain' && (
          <Explain appSetting={appSettingRef.current} setAppStep={setAppStep} />
        )}
        {appStep === 'trial' && (
          <Trial appSetting={appSettingRef.current} setAppStep={setAppStep} />
        )}
        {appStep === 'pre-task' && <PreTask setAppStep={setAppStep} />}
        {appStep === 'task' && (
          <Task
            appSetting={appSettingRef.current}
            addResult={(result: Result) => resultRef.current.push(result)}
            setAppStep={setAppStep}
          />
        )}
        {appStep === 'post-task' && (
          <PostTask
            subject={subjectRef.current}
            resultList={resultRef.current}
            clearResultList={() => {
              resultRef.current = [];
            }}
            setAppStep={setAppStep}
          />
        )}
        {appStep === 'setting' && (
          <Setting
            appSetting={appSettingRef.current}
            setAppSetting={(appSetting: AppSetting) => {
              appSettingRef.current = appSetting;
            }}
            setAppStep={setAppStep}
          />
        )}
      </Container>
    </main>
  );
}

export default App;


